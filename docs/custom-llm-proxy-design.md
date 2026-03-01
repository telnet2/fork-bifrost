# Design: Custom LLM Proxy Using Bifrost as a Library

## Overview

This document describes how to build a custom LLM proxy server using the `github.com/maximhq/bifrost/core` package as a library. The goal is a **minimal, high-performance** proxy that:

- Retains full **tracing**, **Prometheus metrics**, and **distributed tracing** capabilities from Bifrost
- Replaces the complex config-file + web-UI system with **environment-variable-only** or **single YAML configuration**
- Replaces multi-layer authentication with a **single static bearer token** for simplicity
- Uses **FastHTTP + fasthttp/router** (the same framework Bifrost already uses, no reason to switch — it is already the fastest Go HTTP framework, adding ~11µs overhead at 5k RPS)

---

## HTTP Framework Coupling Analysis

### Does Bifrost core use only FastHTTP?

**No — FastHTTP is pervasive, but at two distinct layers with very different implications:**

#### Layer 1: Outbound HTTP client (providers) — deeply embedded, invisible to you

All 45 provider implementations (`openai`, `anthropic`, `gemini`, `bedrock`, `ollama`, etc.) use `fasthttp.Client` internally for outbound calls to provider APIs. This is **inside** the `bifrost/core` module and not something you interact with. You cannot change this without forking the core.

#### Layer 2: Inbound server middleware types — two small coupling points in `core/schemas`

| File | What it does | Impact if using Hertz |
|------|-------------|----------------------|
| `schemas/plugin_native.go` | Defines `BifrostHTTPMiddleware` as `func(next fasthttp.RequestHandler) fasthttp.RequestHandler` | You won't use this type in a Hertz server; skip it |
| `schemas/context_native.go` | `isNonCancellingContext` checks if ctx is `*fasthttp.RequestCtx` | Hertz context won't match; context behaves correctly |
| `core/bifrost.go` | Uses `fasthttp.StatusBadRequest` (the integer `400`) | Trivial constant use, no real coupling |
| `plugins/telemetry` | `HTTPMiddleware()` returns `fasthttp.RequestHandler` | Can't use this method with Hertz; write native Hertz middleware instead |

#### Layer 3: The `BifrostRequest`/`BifrostResponse`/channel API — framework-agnostic

The actual LLM dispatch interface (`bifrost.Init`, `ChatCompletionRequest`, `ChatCompletionStreamRequest`, etc.) is **completely framework-agnostic**. It receives a `*schemas.BifrostContext` (a `context.Context` wrapper) and returns channels/structs. This is what you call from your handler, regardless of whether that handler is FastHTTP, Hertz, Gin, or `net/http`.

---

### Can You Use Hertz (`cloudwego/hertz`)?

**Yes, with minor adaptation work.** Here is exactly what works and what needs rewriting:

| Component | Works with Hertz? | Notes |
|-----------|-------------------|-------|
| `bifrost.Init(...)` | ✅ Yes | Framework-agnostic |
| `client.ChatCompletionRequest(ctx, req)` | ✅ Yes | Pass `context.Context` derived from Hertz request ctx |
| `client.ChatCompletionStreamRequest(...)` | ✅ Yes | Write SSE using Hertz's `c.SetBodyStream` |
| `schemas.LLMPlugin` (PreHook/PostHook) | ✅ Yes | Core plugin interface has no HTTP types |
| `plugins/otel` LLM metrics | ✅ Yes | Pre/post hooks work; HTTP-level tracing middleware needs rewriting |
| `plugins/telemetry` Prometheus LLM metrics | ✅ Yes | `LLMPlugin` interface works; `HTTPMiddleware()` method is skipped |
| `BifrostHTTPMiddleware` type | ❌ Skip | FastHTTP-specific; write equivalent Hertz middleware |
| `telemetry.HTTPMiddleware()` | ❌ Skip | Returns `fasthttp.RequestHandler`; expose `/metrics` via Hertz instead |
| Provider outbound clients | ✅ Transparent | FastHTTP client inside core; invisible to your server code |

#### Hertz-specific notes

Hertz uses **netpoll** (epoll-based) as its network layer on Linux, making it independently competitive with FastHTTP rather than wrapping it. The two frameworks are **not API-compatible** — `*app.RequestContext` and `*fasthttp.RequestCtx` are different types with similar ergonomics.

Hertz shares two transitive dependencies with Bifrost that matter:
- `bytedance/sonic` — same high-performance JSON library; no conflict
- `cloudwego/base64x` — already in Bifrost's dependency graph as an indirect dep (via sonic)

For the `/metrics` Prometheus endpoint in Hertz, use the standard adaptor:

```go
import "github.com/hertz-contrib/adaptor"  // net/http → Hertz adaptor

h.GET("/metrics", adaptor.NewHertzHTTPHandlerFunc(
    promhttp.HandlerFor(registry, promhttp.HandlerOpts{}),
))
```

---

### FastHTTP vs Hertz: Which to Choose?

| Criterion | FastHTTP + fasthttp/router | Hertz |
|-----------|---------------------------|-------|
| Alignment with Bifrost core | Same library, zero friction | Different library, minor adaptation |
| Performance (Linux) | ~6–8µs/req overhead | ~5–7µs/req overhead (netpoll); comparable |
| Middleware reuse from Bifrost | Direct (`BifrostHTTPMiddleware`) | Requires thin adapter |
| SSE streaming | Manual `SetBodyStreamWriter` | `c.SetBodyStream` with `io.Pipe` |
| Ecosystem maturity | Very mature, widely deployed | Younger; ByteDance internal origin |
| HTTP/2 support | ❌ No | ✅ Yes (via ALPN/TLS) |
| Recommendation | **Simplest path** — no adaptation needed | Better if you need HTTP/2 or prefer Hertz ergonomics |

**Bottom line**: FastHTTP is the path of least resistance since the core already depends on it and `BifrostHTTPMiddleware` types match natively. Hertz is a valid alternative (especially for HTTP/2), requiring only ~50 lines of adaptation for middleware and the `/metrics` endpoint.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     Custom LLM Proxy                            │
│                                                                 │
│  ┌─────────────┐    ┌──────────────────────────────────────┐   │
│  │  FastHTTP   │───▶│           Request Pipeline            │   │
│  │  Server     │    │                                      │   │
│  │  (port 8080)│    │  1. Bearer Token Auth Middleware     │   │
│  └─────────────┘    │  2. Trace ID injection               │   │
│                     │  3. BifrostContext creation           │   │
│                     │  4. Bifrost Core (routing, fallback)  │   │
│                     │  5. Prometheus metrics update         │   │
│                     │  6. SSE stream / JSON response        │   │
│                     └──────────────────────────────────────┘   │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                  Bifrost Core Library                     │  │
│  │  (github.com/maximhq/bifrost/core)                       │  │
│  │                                                          │  │
│  │  • Provider pool: OpenAI, Anthropic, Bedrock, Vertex...  │  │
│  │  • Weighted key selection & fallback chains              │  │
│  │  • Plugin pipeline (PreHook → Provider → PostHook)       │  │
│  │  • Concurrency-safe request queues per provider          │  │
│  └───────────────────────────┬──────────────────────────────┘  │
│                              │                                  │
│  ┌───────────────────────────▼──────────────────────────────┐  │
│  │              Observability (reused Bifrost plugins)       │  │
│  │                                                          │  │
│  │  • plugins/telemetry  → Prometheus /metrics endpoint     │  │
│  │  • plugins/otel       → OpenTelemetry trace export       │  │
│  │  • framework/tracing  → In-process trace store           │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              Simple Config (env vars / YAML)              │  │
│  │                                                          │  │
│  │  PROXY_AUTH_TOKEN, OPENAI_API_KEY, ANTHROPIC_API_KEY ... │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Module Layout

```
my-llm-proxy/
├── go.mod
├── main.go                  # Entry point, flag parsing, startup
├── config/
│   └── config.go            # Env-var / YAML config loading
├── account/
│   └── account.go           # Account interface implementation
├── server/
│   ├── server.go            # FastHTTP server, routing setup
│   ├── middleware.go        # Auth, tracing, logging middleware
│   └── handlers.go          # /v1/chat/completions, /v1/embeddings, /metrics, /health
└── observability/
    └── setup.go             # Prometheus plugin + OTEL plugin wiring
```

---

## Dependencies (`go.mod`)

```go
module github.com/your-org/my-llm-proxy

go 1.23

require (
    github.com/maximhq/bifrost/core       v1.4.4  // Core LLM gateway
    github.com/maximhq/bifrost/plugins/telemetry v1.4.24  // Prometheus metrics
    github.com/maximhq/bifrost/plugins/otel      v1.1.23  // OpenTelemetry traces

    github.com/fasthttp/router    v1.5.4   // Router (same as bifrost transport)
    github.com/valyala/fasthttp   v1.68.0  // HTTP server
    github.com/bytedance/sonic    v1.15.0  // Fast JSON
    github.com/prometheus/client_golang v1.23.2
    gopkg.in/yaml.v3              v3.0.1
)
```

> `github.com/maximhq/bifrost/framework` is **not** required. The framework package adds SQLite/PostgreSQL logging, vector stores, and config management — all of which we replace with simpler alternatives.

---

## Configuration

### 1. Environment Variables (Recommended)

```bash
# Proxy authentication
PROXY_AUTH_TOKEN=my-secret-token   # Bearer token clients must present

# Provider API keys (at least one required)
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
MISTRAL_API_KEY=...
GROQ_API_KEY=...
COHERE_API_KEY=...

# Optional: OpenTelemetry export
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
OTEL_SERVICE_NAME=my-llm-proxy

# Optional: server config
PROXY_PORT=8080
PROXY_HOST=0.0.0.0
LOG_LEVEL=info         # debug | info | warn | error
```

### 2. Optional YAML Config (for multi-key load balancing or per-provider tuning)

```yaml
# config.yaml
auth_token: "${PROXY_AUTH_TOKEN}"

providers:
  openai:
    keys:
      - value: "${OPENAI_API_KEY}"
        models: ["gpt-4o", "gpt-4o-mini", "o3-mini"]
        weight: 1.0
      - value: "${OPENAI_API_KEY_2}"         # second key for load balancing
        models: ["gpt-4o-mini"]
        weight: 2.0
    network:
      default_request_timeout_in_seconds: 60
      max_retries: 2

  anthropic:
    keys:
      - value: "${ANTHROPIC_API_KEY}"
        models: ["claude-opus-4-6", "claude-sonnet-4-6"]
        weight: 1.0
    network:
      default_request_timeout_in_seconds: 120

  ollama:
    keys:
      - value: ""                            # No key needed for Ollama
        models: ["llama3.2", "mistral"]
        weight: 1.0
    network:
      base_url: "http://localhost:11434"

otel:
  enabled: true
  collector_url: "${OTEL_EXPORTER_OTLP_ENDPOINT}"
  service_name: "${OTEL_SERVICE_NAME}"
  protocol: http          # http | grpc
  trace_type: genai_extension

prometheus:
  enabled: true
```

---

## Implementation

### `config/config.go` — Simplified Configuration

```go
package config

import (
    "os"

    schemas "github.com/maximhq/bifrost/core/schemas"
    "gopkg.in/yaml.v3"
)

// Config is the flat configuration for the proxy.
type Config struct {
    AuthToken string              `yaml:"auth_token"`
    Providers map[string]Provider `yaml:"providers"`
    OTEL      OTELConfig          `yaml:"otel"`
    Prometheus PrometheusConfig   `yaml:"prometheus"`
}

type Provider struct {
    Keys    []Key           `yaml:"keys"`
    Network schemas.NetworkConfig `yaml:"network"`
}

type Key struct {
    Value  string   `yaml:"value"`
    Models []string `yaml:"models"`
    Weight float64  `yaml:"weight"`
}

type OTELConfig struct {
    Enabled      bool   `yaml:"enabled"`
    CollectorURL string `yaml:"collector_url"`
    ServiceName  string `yaml:"service_name"`
    Protocol     string `yaml:"protocol"`    // "http" | "grpc"
    TraceType    string `yaml:"trace_type"`  // "genai_extension" | "vercel" | "open_inference"
}

type PrometheusConfig struct {
    Enabled bool `yaml:"enabled"`
}

// Load reads config from a YAML file (optional) and overlays environment variables.
func Load(path string) (*Config, error) {
    cfg := &Config{}

    if path != "" {
        data, err := os.ReadFile(path)
        if err == nil {
            if err = yaml.Unmarshal(data, cfg); err != nil {
                return nil, err
            }
        }
    }

    // Overlay env vars — expand ${VAR} placeholders in all string values.
    cfg.AuthToken = expandEnv(cfg.AuthToken)
    for name, p := range cfg.Providers {
        for i := range p.Keys {
            p.Keys[i].Value = expandEnv(p.Keys[i].Value)
        }
        cfg.Providers[name] = p
    }
    cfg.OTEL.CollectorURL = expandEnv(cfg.OTEL.CollectorURL)
    cfg.OTEL.ServiceName  = expandEnv(cfg.OTEL.ServiceName)

    // Auto-detect provider keys from well-known env vars when no YAML is provided.
    if len(cfg.Providers) == 0 {
        cfg.Providers = autoDetect()
    }

    if cfg.AuthToken == "" {
        cfg.AuthToken = os.Getenv("PROXY_AUTH_TOKEN")
    }

    return cfg, nil
}

// autoDetect scans well-known environment variables and builds a provider map.
func autoDetect() map[string]Provider {
    known := map[string]string{
        "openai":     "OPENAI_API_KEY",
        "anthropic":  "ANTHROPIC_API_KEY",
        "mistral":    "MISTRAL_API_KEY",
        "groq":       "GROQ_API_KEY",
        "cohere":     "COHERE_API_KEY",
        "gemini":     "GEMINI_API_KEY",
        "xai":        "XAI_API_KEY",
        "perplexity": "PERPLEXITY_API_KEY",
        "openrouter": "OPENROUTER_API_KEY",
    }
    providers := map[string]Provider{}
    for name, envKey := range known {
        if val := os.Getenv(envKey); val != "" {
            providers[name] = Provider{
                Keys: []Key{{Value: val, Weight: 1.0}},
                Network: schemas.DefaultNetworkConfig,
            }
        }
    }
    // Ollama: no key required, check if base_url is set
    if base := os.Getenv("OLLAMA_BASE_URL"); base != "" {
        providers["ollama"] = Provider{
            Keys: []Key{{Value: "", Weight: 1.0}},
            Network: schemas.NetworkConfig{BaseURL: base, DefaultRequestTimeoutInSeconds: 120},
        }
    }
    return providers
}

func expandEnv(s string) string { return os.ExpandEnv(s) }
```

---

### `account/account.go` — Simplified Account Implementation

The `schemas.Account` interface is the **only** contract Bifrost requires for key management. Our implementation reads from the flat config and resolves provider settings.

```go
package account

import (
    "context"
    "fmt"

    schemas "github.com/maximhq/bifrost/core/schemas"
    "github.com/your-org/my-llm-proxy/config"
)

// SimpleAccount implements schemas.Account using a flat config.
type SimpleAccount struct {
    cfg *config.Config
}

func New(cfg *config.Config) *SimpleAccount {
    return &SimpleAccount{cfg: cfg}
}

// GetConfiguredProviders returns the list of provider names from config.
func (a *SimpleAccount) GetConfiguredProviders() ([]schemas.ModelProvider, error) {
    providers := make([]schemas.ModelProvider, 0, len(a.cfg.Providers))
    for name := range a.cfg.Providers {
        providers = append(providers, schemas.ModelProvider(name))
    }
    return providers, nil
}

// GetKeysForProvider returns API keys for a provider, supporting weighted load balancing.
func (a *SimpleAccount) GetKeysForProvider(ctx context.Context, provider schemas.ModelProvider) ([]schemas.Key, error) {
    p, ok := a.cfg.Providers[string(provider)]
    if !ok {
        return nil, fmt.Errorf("provider %q not configured", provider)
    }
    keys := make([]schemas.Key, len(p.Keys))
    for i, k := range p.Keys {
        w := k.Weight
        if w == 0 {
            w = 1.0
        }
        keys[i] = schemas.Key{
            ID:     fmt.Sprintf("%s-key-%d", provider, i),
            Value:  schemas.EnvVar(k.Value),
            Models: k.Models,
            Weight: w,
        }
    }
    return keys, nil
}

// GetConfigForProvider returns network and concurrency settings for a provider.
func (a *SimpleAccount) GetConfigForProvider(provider schemas.ModelProvider) (*schemas.ProviderConfig, error) {
    p, ok := a.cfg.Providers[string(provider)]
    if !ok {
        return nil, fmt.Errorf("provider %q not configured", provider)
    }
    netCfg := p.Network
    if netCfg.DefaultRequestTimeoutInSeconds == 0 {
        netCfg = schemas.DefaultNetworkConfig
        if p.Network.BaseURL != "" {
            netCfg.BaseURL = p.Network.BaseURL
        }
    }
    return &schemas.ProviderConfig{
        NetworkConfig:            netCfg,
        ConcurrencyAndBufferSize: schemas.DefaultConcurrencyAndBufferSize,
    }, nil
}
```

---

### `observability/setup.go` — Reusing Bifrost's Observability Plugins

```go
package observability

import (
    schemas "github.com/maximhq/bifrost/core/schemas"
    "github.com/maximhq/bifrost/plugins/otel"
    "github.com/maximhq/bifrost/plugins/telemetry"
    "github.com/maximhq/bifrost/framework/modelcatalog"
    "github.com/prometheus/client_golang/prometheus"
    "github.com/your-org/my-llm-proxy/config"
)

// Setup initializes the Prometheus and OTEL plugins from config.
// Returns the list of LLM plugins to register with Bifrost, and the
// Prometheus registry to expose on /metrics.
func Setup(cfg *config.Config, logger schemas.Logger) (llmPlugins []schemas.LLMPlugin, registry *prometheus.Registry) {
    registry = prometheus.NewRegistry()

    // ── Prometheus Metrics ─────────────────────────────────────────────────
    if cfg.Prometheus.Enabled {
        catalog, _ := modelcatalog.NewModelCatalog() // pricing for cost metrics

        promPlugin, err := telemetry.NewPrometheusPlugin(
            catalog,
            logger,
            registry,
            nil, // no push gateway
        )
        if err == nil {
            llmPlugins = append(llmPlugins, promPlugin)
        }
    }

    // ── OpenTelemetry Traces ───────────────────────────────────────────────
    if cfg.OTEL.Enabled && cfg.OTEL.CollectorURL != "" {
        otelPlugin, err := otel.NewOtelPlugin(otel.Config{
            ServiceName:  cfg.OTEL.ServiceName,
            CollectorURL: cfg.OTEL.CollectorURL,
            Protocol:     otel.Protocol(cfg.OTEL.Protocol),
            TraceType:    otel.TraceType(cfg.OTEL.TraceType),
        }, logger)
        if err == nil {
            llmPlugins = append(llmPlugins, otelPlugin)
        }
    }

    return llmPlugins, registry
}
```

---

### `server/middleware.go` — Simplified Auth + Trace Injection

```go
package server

import (
    "strings"

    "github.com/valyala/fasthttp"
    schemas "github.com/maximhq/bifrost/core/schemas"
    "github.com/google/uuid"
)

// AuthMiddleware enforces a static bearer token.
// Skip auth if no token is configured (development mode).
func AuthMiddleware(token string, next fasthttp.RequestHandler) fasthttp.RequestHandler {
    if token == "" {
        return next // no-auth mode
    }
    return func(ctx *fasthttp.RequestCtx) {
        auth := string(ctx.Request.Header.Peek("Authorization"))
        if !strings.EqualFold(strings.TrimPrefix(auth, "Bearer "), token) {
            ctx.SetStatusCode(fasthttp.StatusUnauthorized)
            ctx.SetBodyString(`{"error":"unauthorized"}`)
            return
        }
        next(ctx)
    }
}

// TraceMiddleware creates a BifrostContext with a unique trace ID per request
// and injects it into the fasthttp user values for downstream handlers.
// It also honours the W3C traceparent header for distributed tracing.
func TraceMiddleware(next fasthttp.RequestHandler) fasthttp.RequestHandler {
    return func(ctx *fasthttp.RequestCtx) {
        traceID := uuid.New().String()

        // Honour W3C traceparent for distributed tracing (optional).
        if tp := string(ctx.Request.Header.Peek("traceparent")); tp != "" {
            // Parse the trace ID from the W3C traceparent header (format: 00-<traceID>-<spanID>-<flags>)
            parts := strings.Split(tp, "-")
            if len(parts) == 4 {
                traceID = parts[1]
            }
        }

        bifrostCtx, cancel := schemas.NewBifrostContextWithCancel(ctx)
        defer cancel()

        ctx.SetUserValue(schemas.BifrostContextKeyTraceID, traceID)
        ctx.SetUserValue("bifrost-ctx", bifrostCtx)
        next(ctx)
    }
}

// getBifrostContext retrieves the BifrostContext stored by TraceMiddleware.
func getBifrostContext(ctx *fasthttp.RequestCtx) *schemas.BifrostContext {
    if v := ctx.UserValue("bifrost-ctx"); v != nil {
        if bc, ok := v.(*schemas.BifrostContext); ok {
            return bc
        }
    }
    bc, _ := schemas.NewBifrostContextWithCancel(ctx)
    return bc
}
```

---

### `server/handlers.go` — HTTP Handlers

```go
package server

import (
    "github.com/bytedance/sonic"
    "github.com/valyala/fasthttp"
    bifrost "github.com/maximhq/bifrost/core"
    schemas "github.com/maximhq/bifrost/core/schemas"
)

type Handler struct {
    client *bifrost.Bifrost
}

func NewHandler(client *bifrost.Bifrost) *Handler {
    return &Handler{client: client}
}

// ChatCompletions handles POST /v1/chat/completions
// Accepts the same request body as OpenAI's API.
func (h *Handler) ChatCompletions(ctx *fasthttp.RequestCtx) {
    var req schemas.BifrostChatRequest
    if err := sonic.Unmarshal(ctx.PostBody(), &req); err != nil {
        ctx.SetStatusCode(fasthttp.StatusBadRequest)
        ctx.SetBodyString(`{"error":"invalid request body"}`)
        return
    }

    bifrostCtx := getBifrostContext(ctx)

    // Streaming path
    if req.Params != nil && req.Params.Stream != nil && *req.Params.Stream {
        stream, bifrostErr := h.client.ChatCompletionStreamRequest(bifrostCtx, &req)
        if bifrostErr != nil {
            writeError(ctx, bifrostErr)
            return
        }
        writeSSE(ctx, stream)
        return
    }

    // Non-streaming path
    resp, bifrostErr := h.client.ChatCompletionRequest(bifrostCtx, &req)
    if bifrostErr != nil {
        writeError(ctx, bifrostErr)
        return
    }
    body, _ := sonic.Marshal(resp)
    ctx.SetContentType("application/json")
    ctx.SetBody(body)
}

// Embeddings handles POST /v1/embeddings
func (h *Handler) Embeddings(ctx *fasthttp.RequestCtx) {
    var req schemas.BifrostEmbeddingRequest
    if err := sonic.Unmarshal(ctx.PostBody(), &req); err != nil {
        ctx.SetStatusCode(fasthttp.StatusBadRequest)
        ctx.SetBodyString(`{"error":"invalid request body"}`)
        return
    }
    resp, bifrostErr := h.client.EmbeddingRequest(getBifrostContext(ctx), &req)
    if bifrostErr != nil {
        writeError(ctx, bifrostErr)
        return
    }
    body, _ := sonic.Marshal(resp)
    ctx.SetContentType("application/json")
    ctx.SetBody(body)
}

// Health handles GET /health
func (h *Handler) Health(ctx *fasthttp.RequestCtx) {
    ctx.SetContentType("application/json")
    ctx.SetBodyString(`{"status":"ok"}`)
}

// writeError serialises a BifrostError into an OpenAI-compatible JSON error response.
func writeError(ctx *fasthttp.RequestCtx, err *schemas.BifrostError) {
    status := fasthttp.StatusInternalServerError
    if err.StatusCode != nil {
        status = *err.StatusCode
    }
    ctx.SetStatusCode(status)
    ctx.SetContentType("application/json")
    body, _ := sonic.Marshal(map[string]any{
        "error": map[string]any{
            "message": err.Error.Message,
            "type":    err.Error.Type,
            "code":    err.Error.Code,
        },
    })
    ctx.SetBody(body)
}

// writeSSE streams Server-Sent Events from a Bifrost stream channel.
func writeSSE(ctx *fasthttp.RequestCtx, stream chan *schemas.BifrostStreamChunk) {
    ctx.SetContentType("text/event-stream")
    ctx.Response.Header.Set("Cache-Control", "no-cache")
    ctx.Response.Header.Set("Connection", "keep-alive")
    ctx.SetBodyStreamWriter(func(w *bufio.Writer) {
        for chunk := range stream {
            if chunk == nil {
                break
            }
            data, err := sonic.Marshal(chunk)
            if err != nil {
                continue
            }
            fmt.Fprintf(w, "data: %s\n\n", data)
            w.Flush()
        }
        fmt.Fprint(w, "data: [DONE]\n\n")
        w.Flush()
    })
}
```

---

### `server/server.go` — FastHTTP Server Wiring

```go
package server

import (
    "context"
    "fmt"
    "net"
    "net/http"

    "github.com/fasthttp/router"
    "github.com/valyala/fasthttp"
    "github.com/valyala/fasthttp/fasthttpadaptor"
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promhttp"
    bifrost "github.com/maximhq/bifrost/core"
    schemas "github.com/maximhq/bifrost/core/schemas"

    "github.com/your-org/my-llm-proxy/account"
    "github.com/your-org/my-llm-proxy/config"
    "github.com/your-org/my-llm-proxy/observability"
)

// Proxy is the custom LLM proxy server.
type Proxy struct {
    cfg      *config.Config
    client   *bifrost.Bifrost
    registry *prometheus.Registry
    logger   schemas.Logger
    server   *fasthttp.Server
}

// New creates a new Proxy from config.
func New(cfg *config.Config) (*Proxy, error) {
    logger := bifrost.NewDefaultLogger(schemas.LogLevelInfo)

    // Set up observability plugins (Prometheus + OTEL).
    llmPlugins, registry := observability.Setup(cfg, logger)

    // Build the Bifrost core client.
    acc := account.New(cfg)
    client, err := bifrost.Init(context.Background(), schemas.BifrostConfig{
        Account:         acc,
        LLMPlugins:      llmPlugins,
        Logger:          logger,
        InitialPoolSize: 5000,
    })
    if err != nil {
        return nil, fmt.Errorf("bifrost init: %w", err)
    }

    return &Proxy{
        cfg:      cfg,
        client:   client,
        registry: registry,
        logger:   logger,
    }, nil
}

// Start listens on host:port and blocks until the server stops.
func (p *Proxy) Start(host, port string) error {
    h := NewHandler(p.client)
    r := router.New()

    // ── Inference endpoints ────────────────────────────────────────────────
    r.POST("/v1/chat/completions", h.ChatCompletions)
    r.POST("/v1/embeddings",       h.Embeddings)
    r.GET("/health",               h.Health)

    // ── Metrics endpoint (net/http handler adapted for fasthttp) ───────────
    metricsHandler := fasthttpadaptor.NewFastHTTPHandler(
        promhttp.HandlerFor(p.registry, promhttp.HandlerOpts{}),
    )
    r.GET("/metrics", metricsHandler)

    // ── Middleware chain ───────────────────────────────────────────────────
    // Order: TraceMiddleware → AuthMiddleware → router
    pipeline := TraceMiddleware(
        AuthMiddleware(p.cfg.AuthToken, r.Handler),
    )

    p.server = &fasthttp.Server{
        Handler:            pipeline,
        Name:               "my-llm-proxy",
        ReadBufferSize:     64 * 1024,
        WriteBufferSize:    64 * 1024,
        MaxRequestBodySize: 64 * 1024 * 1024, // 64 MB (for multipart uploads)
    }

    addr := net.JoinHostPort(host, port)
    p.logger.Info("proxy listening on %s", addr)
    return p.server.ListenAndServe(addr)
}

// Shutdown gracefully stops the server.
func (p *Proxy) Shutdown() error {
    return p.server.Shutdown()
}
```

---

### `main.go` — Entry Point

```go
package main

import (
    "flag"
    "log"
    "os"
    "os/signal"
    "syscall"

    "github.com/your-org/my-llm-proxy/config"
    "github.com/your-org/my-llm-proxy/server"
)

func main() {
    configPath := flag.String("config", "", "Path to YAML config file (optional)")
    host        := flag.String("host",   "0.0.0.0", "Bind host")
    port        := flag.String("port",   "8080",    "Bind port")
    flag.Parse()

    cfg, err := config.Load(*configPath)
    if err != nil {
        log.Fatalf("load config: %v", err)
    }

    proxy, err := server.New(cfg)
    if err != nil {
        log.Fatalf("create proxy: %v", err)
    }

    // Graceful shutdown on SIGINT / SIGTERM
    go func() {
        sig := make(chan os.Signal, 1)
        signal.Notify(sig, syscall.SIGINT, syscall.SIGTERM)
        <-sig
        if err := proxy.Shutdown(); err != nil {
            log.Printf("shutdown error: %v", err)
        }
    }()

    if err := proxy.Start(*host, *port); err != nil {
        log.Fatalf("server error: %v", err)
    }
}
```

---

## Metrics Captured (Out of the Box)

The `plugins/telemetry` Prometheus plugin automatically registers the following metrics on `/metrics`:

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `bifrost_upstream_requests_total` | Counter | `provider`, `model`, `status` | Total upstream LLM calls |
| `bifrost_upstream_latency_seconds` | Histogram | `provider`, `model` | End-to-end latency |
| `bifrost_input_tokens_total` | Counter | `provider`, `model` | Total input tokens |
| `bifrost_output_tokens_total` | Counter | `provider`, `model` | Total output tokens |
| `bifrost_error_requests_total` | Counter | `provider`, `model`, `error_type` | Error breakdown |
| `bifrost_stream_first_token_latency_seconds` | Histogram | `provider`, `model` | TTFT for streaming |
| `bifrost_stream_inter_token_latency_seconds` | Histogram | `provider`, `model` | Inter-token latency |
| `bifrost_cost_total` | Counter | `provider`, `model` | Estimated cost in USD |

---

## Tracing (OpenTelemetry)

The `plugins/otel` plugin exports OpenTelemetry spans with **GenAI semantic conventions** to any OTLP-compatible backend (Jaeger, Tempo, Honeycomb, Datadog, etc.).

Each request produces spans including:
- **Span name**: `gen_ai.chat` / `gen_ai.embeddings`
- **Attributes**: `gen_ai.provider`, `gen_ai.model`, `gen_ai.input.messages`, token counts, cost, finish reason
- **Streaming**: TTFT and chunk count accumulated automatically via `CreateStreamAccumulator`

Configure via environment:
```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
OTEL_SERVICE_NAME=my-llm-proxy
```

---

## Key Bifrost Core Concepts Used

### 1. `schemas.Account` Interface

The three-method interface Bifrost uses to resolve keys at request time:

```go
type Account interface {
    GetConfiguredProviders() ([]ModelProvider, error)
    GetKeysForProvider(ctx context.Context, providerKey ModelProvider) ([]Key, error)
    GetConfigForProvider(providerKey ModelProvider) (*ProviderConfig, error)
}
```

Our `SimpleAccount` reads from the in-memory config loaded at startup. For dynamic key sources (databases, Vault), implement this interface against your data store.

### 2. `schemas.LLMPlugin` Interface

Pre/post hooks wrapping every provider call:

```go
type LLMPlugin interface {
    BasePlugin
    PreLLMHook(ctx *BifrostContext, req *BifrostRequest) (*BifrostRequest, *LLMPluginShortCircuit, error)
    PostLLMHook(ctx *BifrostContext, resp *BifrostResponse, err *BifrostError) (*BifrostResponse, *BifrostError, error)
}
```

Both `telemetry.PrometheusPlugin` and `otel.OtelPlugin` implement `LLMPlugin`. Register them in `BifrostConfig.LLMPlugins`.

### 3. Automatic Fallbacks

Declare fallbacks in the request body:

```json
{
  "model": "openai/gpt-4o",
  "fallbacks": [
    {"provider": "anthropic", "model": "claude-sonnet-4-6"},
    {"provider": "groq",      "model": "llama-3.3-70b-versatile"}
  ],
  "messages": [...]
}
```

Bifrost handles retries and provider switching transparently.

### 4. Load Balancing

Multiple keys for the same provider are automatically load-balanced using the `weight` field. No additional configuration is required.

### 5. Concurrency Model

Bifrost uses per-provider buffered channels (goroutine pools) for request dispatch. The `InitialPoolSize` (default: 5000) pre-allocates channel message objects to minimize GC pressure. At 5k RPS the core adds ~11µs overhead.

---

## Alternative: Hertz Server Wiring

If you prefer Hertz, the only changes are in `server/server.go` and `server/handlers.go`. The `config`, `account`, and `observability` packages are **identical**.

### `server/server.go` with Hertz

```go
package server

import (
    "context"

    "github.com/cloudwego/hertz/pkg/app"
    "github.com/cloudwego/hertz/pkg/app/server"
    "github.com/cloudwego/hertz/pkg/common/adaptor"    // net/http → Hertz adaptor
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promhttp"
    bifrost "github.com/maximhq/bifrost/core"
    schemas "github.com/maximhq/bifrost/core/schemas"

    "github.com/your-org/my-llm-proxy/account"
    "github.com/your-org/my-llm-proxy/config"
    "github.com/your-org/my-llm-proxy/observability"
)

type Proxy struct {
    cfg      *config.Config
    client   *bifrost.Bifrost
    registry *prometheus.Registry
    logger   schemas.Logger
}

func New(cfg *config.Config) (*Proxy, error) {
    logger := bifrost.NewDefaultLogger(schemas.LogLevelInfo)
    llmPlugins, registry := observability.Setup(cfg, logger)

    acc := account.New(cfg)
    client, err := bifrost.Init(context.Background(), schemas.BifrostConfig{
        Account:         acc,
        LLMPlugins:      llmPlugins,
        Logger:          logger,
        InitialPoolSize: 5000,
    })
    if err != nil {
        return nil, err
    }
    return &Proxy{cfg: cfg, client: client, registry: registry, logger: logger}, nil
}

func (p *Proxy) Start(host, port string) error {
    h := server.Default(server.WithHostPorts(host + ":" + port))

    // ── Auth middleware ─────────────────────────────────────────────────────
    if p.cfg.AuthToken != "" {
        h.Use(func(c context.Context, ctx *app.RequestContext) {
            auth := string(ctx.GetHeader("Authorization"))
            if len(auth) < 8 || auth[7:] != p.cfg.AuthToken {
                ctx.AbortWithStatusJSON(401, map[string]string{"error": "unauthorized"})
                return
            }
            ctx.Next(c)
        })
    }

    handler := &Handler{client: p.client}

    h.POST("/v1/chat/completions", handler.ChatCompletions)
    h.POST("/v1/embeddings",       handler.Embeddings)
    h.GET("/health",               handler.Health)

    // ── Prometheus via net/http adaptor ─────────────────────────────────────
    metricsHTTP := promhttp.HandlerFor(p.registry, promhttp.HandlerOpts{})
    h.GET("/metrics", adaptor.NewHertzHTTPHandlerFunc(metricsHTTP.ServeHTTP))

    h.Spin()
    return nil
}
```

### `server/handlers.go` with Hertz

```go
package server

import (
    "bufio"
    "context"
    "fmt"

    "github.com/bytedance/sonic"
    "github.com/cloudwego/hertz/pkg/app"
    bifrost "github.com/maximhq/bifrost/core"
    schemas "github.com/maximhq/bifrost/core/schemas"
)

type Handler struct{ client *bifrost.Bifrost }

func (h *Handler) ChatCompletions(c context.Context, ctx *app.RequestContext) {
    var req schemas.BifrostChatRequest
    if err := sonic.Unmarshal(ctx.Request.Body(), &req); err != nil {
        ctx.AbortWithStatusJSON(400, map[string]string{"error": "invalid body"})
        return
    }

    // Wrap Hertz context into BifrostContext
    bifrostCtx, cancel := schemas.NewBifrostContextWithCancel(c)
    defer cancel()

    if req.Params != nil && req.Params.Stream != nil && *req.Params.Stream {
        stream, bifrostErr := h.client.ChatCompletionStreamRequest(bifrostCtx, &req)
        if bifrostErr != nil {
            ctx.AbortWithStatusJSON(500, map[string]string{"error": bifrostErr.Error.Message})
            return
        }
        // SSE via Hertz chunked streaming
        ctx.Response.Header.Set("Content-Type", "text/event-stream")
        ctx.Response.Header.Set("Cache-Control", "no-cache")
        ctx.SetBodyStream(newSSEReader(stream), -1)
        return
    }

    resp, bifrostErr := h.client.ChatCompletionRequest(bifrostCtx, &req)
    if bifrostErr != nil {
        ctx.AbortWithStatusJSON(500, map[string]string{"error": bifrostErr.Error.Message})
        return
    }
    body, _ := sonic.Marshal(resp)
    ctx.Data(200, "application/json", body)
}

func (h *Handler) Embeddings(c context.Context, ctx *app.RequestContext) {
    var req schemas.BifrostEmbeddingRequest
    if err := sonic.Unmarshal(ctx.Request.Body(), &req); err != nil {
        ctx.AbortWithStatusJSON(400, map[string]string{"error": "invalid body"})
        return
    }
    bifrostCtx, cancel := schemas.NewBifrostContextWithCancel(c)
    defer cancel()
    resp, bifrostErr := h.client.EmbeddingRequest(bifrostCtx, &req)
    if bifrostErr != nil {
        ctx.AbortWithStatusJSON(500, map[string]string{"error": bifrostErr.Error.Message})
        return
    }
    body, _ := sonic.Marshal(resp)
    ctx.Data(200, "application/json", body)
}

func (h *Handler) Health(_ context.Context, ctx *app.RequestContext) {
    ctx.Data(200, "application/json", []byte(`{"status":"ok"}`))
}

// newSSEReader returns an io.Reader that serialises stream chunks as SSE events.
func newSSEReader(stream chan *schemas.BifrostStreamChunk) *io.PipeReader {
    pr, pw := io.Pipe()
    go func() {
        w := bufio.NewWriter(pw)
        for chunk := range stream {
            if chunk == nil {
                break
            }
            data, _ := sonic.Marshal(chunk)
            fmt.Fprintf(w, "data: %s\n\n", data)
            w.Flush()
        }
        fmt.Fprint(w, "data: [DONE]\n\n")
        w.Flush()
        pw.Close()
    }()
    return pr
}
```

The **key differences** from the FastHTTP version are:
1. `*app.RequestContext` instead of `*fasthttp.RequestCtx`
2. `ctx.Request.Body()` instead of `ctx.PostBody()`
3. `ctx.SetBodyStream(reader, -1)` instead of `ctx.SetBodyStreamWriter`
4. Hertz middleware uses `ctx.Next(c)` / `ctx.Abort()` instead of calling `next(ctx)`
5. `/metrics` uses the `adaptor` package to bridge `net/http.Handler` → Hertz

Everything else — `config`, `account`, `observability` packages, and the Bifrost core calls — is **identical**.

---

## Extending the Proxy

### Custom Authentication (e.g., JWT)

Replace `AuthMiddleware` in `server/middleware.go` with a JWT validator. The decoded claims (user ID, org, budget limits) can be injected into `BifrostContext` for downstream use by custom `LLMPlugin`s.

### Per-User Rate Limiting

Implement a custom `LLMPlugin` that checks a Redis counter in `PreLLMHook` and returns `LLMPluginShortCircuit` with HTTP 429 when the limit is exceeded.

### Request Logging to a Database

Implement `ObservabilityPlugin.Inject(trace *schemas.Trace)` to receive completed traces asynchronously and write them to your storage backend.

### Adding More Endpoints

| Endpoint | Handler Method |
|----------|---------------|
| `POST /v1/completions` | `client.TextCompletionRequest()` |
| `POST /v1/audio/speech` | `client.SpeechRequest()` |
| `POST /v1/images/generations` | `client.ImageGenerationRequest()` |
| `POST /v1/audio/transcriptions` | `client.TranscriptionRequest()` |
| `POST /v1/embeddings` | `client.EmbeddingRequest()` |
| `POST /v1/rerank` | `client.RerankRequest()` |

---

## Running the Proxy

```bash
# Minimal setup — auto-detect keys from environment
export PROXY_AUTH_TOKEN=my-secret
export OPENAI_API_KEY=sk-...
export ANTHROPIC_API_KEY=sk-ant-...

go run . -port 8080

# With YAML config
go run . -config ./config.yaml -port 8080

# Make a request
curl http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer my-secret" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "openai/gpt-4o-mini",
    "messages": [{"role":"user","content":"Hello!"}]
  }'

# View Prometheus metrics
curl http://localhost:8080/metrics
```

---

## What Is Simplified vs. Full Bifrost

| Feature | Full Bifrost Transport | Custom Proxy |
|---------|------------------------|--------------|
| Authentication | Multi-layer: virtual keys, teams, OAuth2, session tokens | Single static bearer token (extendable) |
| Configuration | JSON file + HTTP API + Web UI + database | Env vars + optional YAML |
| Key management | SQLite/PostgreSQL-backed ConfigStore | In-memory from config at startup |
| Logging | SQLite/PostgreSQL async log store | (not included; add your own if needed) |
| Governance | Budget tracking, rate limits, teams, customers | (not included; add custom `LLMPlugin`) |
| UI | Built-in React web interface | None |
| Tracing | ✅ Full OTEL via plugin | ✅ Same via plugin |
| Prometheus | ✅ Full metrics via plugin | ✅ Same via plugin |
| Providers | ✅ All 20+ providers | ✅ Same (all via core) |
| Fallbacks | ✅ Multi-hop | ✅ Same |
| Streaming | ✅ SSE for all types | ✅ SSE (implement per endpoint) |
| MCP tools | ✅ Full MCP gateway | ❌ (omitted for simplicity) |

---

## Conclusion

Yes — building a custom LLM proxy using Bifrost as a library is entirely feasible. The `github.com/maximhq/bifrost/core` package is designed as an embeddable Go library. The three-method `Account` interface is the only required extension point. All observability capabilities (Prometheus, OpenTelemetry, distributed tracing, streaming TTFT metrics) are available as-is through the `plugins/telemetry` and `plugins/otel` packages.

The resulting proxy is ~500 lines of Go code vs. the 800KB+ of the full Bifrost transport, while retaining identical performance characteristics and the full provider ecosystem.
