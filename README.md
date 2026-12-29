# Wayne Aki

**Go backend engineer · AI developer tools**

I build backend services and developer tools in Go. Public work leads with [iroha-code](https://github.com/Planckbaka/iroha-code), a terminal coding-agent CLI. I also use Python and write engineering notes on backends, concurrency, and model inference.

[中文](README.zh-CN.md) · [Notes](https://high-end-portfolio.1229773363.workers.dev) · [Email](mailto:akiwayne24@gmail.com) · Shanghai, China

## iroha-code

[iroha-code](https://github.com/Planckbaka/iroha-code) is a Go coding agent for the repository you launch it in. The shipped command is `iroha`.

- **Terminal UI:** custom TUI with lipgloss, glamour, and a differential screen renderer.
- **Model providers:** OpenAI-compatible HTTP adapters, plus Genkit for Claude and Gemini.
- **Permission modes and hooks:** default, plan, and auto gates around tool use, with hook pipelines.
- **Local tools and sessions:** file and shell tools, saved sessions, and a headless `--print` mode.

```bash
go install github.com/Planckbaka/iroha-code/cmd/iroha@latest
```

macOS and Linux archives are on the [v0.1.0 release page](https://github.com/Planckbaka/iroha-code/releases/tag/v0.1.0).

The v0.1.0 archives and `go install …@latest` predate `--print` and other capabilities that landed on `main` after that tag, including `iroha marketplace`, in-session `/model <name>`, `iroha version`, and `iroha update`. Until the next release, build `main` with `@main` for those:

```bash
go install github.com/Planckbaka/iroha-code/cmd/iroha@main
```

## Other public work

- **[dsh-plugin-github-workflows](https://github.com/Planckbaka/dsh-plugin-github-workflows)** — zero-dependency GitHub workflows for DeepSeek Harness, built on the GitHub CLI. Typed tools, argv-based commands, and confirmation gates for destructive actions.
- **[better-translate](https://github.com/Planckbaka/better-translate)** — browser translation extension that uses LLMs as the translation engine, with context-aware selection translation and local provider management.

## Private work in progress

**pi-go** is a private coding-agent runtime (sessions, tools, and protocol clients). The source stays private. [Scope note](docs/pi-go.md).

## Contributions

Merged pull requests:

- **[gin-gonic/gin #4453](https://github.com/gin-gonic/gin/pull/4453)** — merged to v1.12. Integration tests wait for server readiness with exponential backoff instead of fixed sleeps, and cover rebuilding the 404 middleware chain.
- **[gin-gonic/website #363](https://github.com/gin-gonic/website/pull/363)** — the Chinese single-file upload example passes its declared destination to `SaveUploadedFile`.
- **[gin-gonic/website #359](https://github.com/gin-gonic/website/pull/359)** — Chinese encoding guide: JSON library options, build tags, and CPU requirements.
- **[zeromicro/autodoc #13](https://github.com/zeromicro/autodoc/pull/13)** and **[#14](https://github.com/zeromicro/autodoc/pull/14)** — JWT authentication examples use `@server (jwt: Auth)` block syntax.

## Writing

Engineering notes, a research monograph, and runnable labs: [Planck's Space](https://high-end-portfolio.1229773363.workers.dev). Study notes for MIT 18.06: [linear algebra](https://planckbaka.github.io/18.06-linear-algebra/).

## Engineering focus

**Go backends:** API design, concurrency, cancellation, and testable service boundaries.<br>
**AI developer tools:** tool execution, session management, and failure handling.<br>
**Currently learning:** model serving, latency/throughput measurement, and memory tradeoffs.

## Connect

Go backends, AI developer tools, or open source: [akiwayne24@gmail.com](mailto:akiwayne24@gmail.com).
