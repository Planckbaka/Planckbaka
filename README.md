# Wayne Aki

**Go backend engineer · AI developer tools**

I build backend services and developer tools in Go. Public work leads with [iroha-code](https://github.com/Planckbaka/iroha-code), a terminal AI-agent CLI. I also use Python and am learning model serving and inference performance.

[中文](README.zh-CN.md) · [Blog](https://high-end-portfolio.1229773363.workers.dev) · [Email](mailto:akiwayne24@gmail.com) · Shanghai, China

## iroha-code

[iroha-code](https://github.com/Planckbaka/iroha-code) is a Go AI-agent CLI.

- **Genkit routing:** one interface across multiple model providers.
- **Bubble Tea TUI:** interactive terminal sessions.
- **HITL and hooks:** approval gates and hook pipelines around tool use.
- **Local tools and traces:** file and shell tools, with OpenTelemetry tracing.

## Private work in progress

**pi-go** is a private coding-agent runtime (sessions, tools, and protocol clients). The source stays private.

## Contributions

Merged pull requests:

- **[gin-gonic/gin #4453](https://github.com/gin-gonic/gin/pull/4453)** — merged to v1.12. Integration tests wait for server readiness with exponential backoff instead of fixed sleeps, and cover rebuilding the 404 middleware chain.
- **[gin-gonic/website #363](https://github.com/gin-gonic/website/pull/363)** — the Chinese single-file upload example passes its declared destination to `SaveUploadedFile`.
- **[gin-gonic/website #359](https://github.com/gin-gonic/website/pull/359)** — Chinese encoding guide: JSON library options, build tags, and CPU requirements.

## Engineering focus

**Go backends:** API design, concurrency, cancellation, and testable service boundaries.<br>
**AI developer tools:** tool execution, session management, and failure handling.<br>
**Currently learning:** model serving, latency/throughput measurement, and memory tradeoffs.

## Connect

Engineering notes: [Planck's Space](https://high-end-portfolio.1229773363.workers.dev). Go backends, AI developer tools, or open source: [akiwayne24@gmail.com](mailto:akiwayne24@gmail.com).
