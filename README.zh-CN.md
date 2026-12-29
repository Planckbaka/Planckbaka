# Wayne Aki

**Go 后端工程师 · AI 开发工具**

我使用 Go 构建后端服务和开发工具。公开工作以 [iroha-code](https://github.com/Planckbaka/iroha-code) 为主：一个终端里的 Coding Agent CLI。我也使用 Python，并撰写后端、并发和模型推理相关的工程笔记。

[English](README.md) · [笔记](https://high-end-portfolio.1229773363.workers.dev) · [邮箱](mailto:akiwayne24@gmail.com) · 中国上海

## iroha-code

[iroha-code](https://github.com/Planckbaka/iroha-code) 是用 Go 编写的 Coding Agent，在你启动它的仓库里工作。发布的命令名是 `iroha`。

- **终端界面：** 自绘 TUI，使用 lipgloss、glamour 和差分屏幕渲染。
- **模型提供商：** OpenAI 兼容的 HTTP 适配器，Claude 与 Gemini 走 Genkit。
- **权限模式与 hooks：** default、plan、auto 三种工具调用闸门，以及 hook 流程。
- **本地工具与会话：** 文件和 shell 工具、可恢复会话，以及无界面的 `--print` 模式。

```bash
go install github.com/Planckbaka/iroha-code/cmd/iroha@latest
```

macOS 与 Linux 安装包见 [v0.1.0 发布页](https://github.com/Planckbaka/iroha-code/releases/tag/v0.1.0)。

v0.1.0 安装包和 `go install …@latest` 早于 `--print`，也早于该 tag 之后进入 `main` 的其他能力，包括 `iroha marketplace`、会话内 `/model <name>`、`iroha version` 和 `iroha update`。在下一个版本发布前，可用 `@main` 构建：

```bash
go install github.com/Planckbaka/iroha-code/cmd/iroha@main
```

## 其他公开工作

- **[dsh-plugin-github-workflows](https://github.com/Planckbaka/dsh-plugin-github-workflows)** — 基于 GitHub CLI、零依赖的 DeepSeek Harness GitHub 工作流插件。类型化工具、按 argv 构造命令，破坏性操作需要确认。
- **[better-translate](https://github.com/Planckbaka/better-translate)** — 把 LLM 当作翻译引擎的浏览器翻译扩展，支持带上下文的划词翻译，以及本地的供应商与模型管理。

## 私有进行中

**pi-go** 是私有的 Coding Agent 运行时（会话、工具和协议客户端）。源码保持私有。[范围说明](docs/pi-go.md)。

## 开源贡献

已合并的 Pull Request：

- **[gin-gonic/gin #4453](https://github.com/gin-gonic/gin/pull/4453)** — 已合并到 v1.12。集成测试用指数退避的服务就绪检查替换固定等待，并补充重建 404 中间件链的测试。
- **[gin-gonic/website #363](https://github.com/gin-gonic/website/pull/363)** — 中文单文件上传示例把已声明的目标路径传给 `SaveUploadedFile`。
- **[gin-gonic/website #359](https://github.com/gin-gonic/website/pull/359)** — 中文编码文档：JSON 库选项、构建标签和 CPU 要求。
- **[zeromicro/autodoc #13](https://github.com/zeromicro/autodoc/pull/13)** 与 **[#14](https://github.com/zeromicro/autodoc/pull/14)** — JWT 认证示例改为 `@server (jwt: Auth)` 块语法。

## 写作

工程笔记、研究专著和可运行实验：[Planck's Space](https://high-end-portfolio.1229773363.workers.dev)。MIT 18.06 学习笔记：[线性代数](https://planckbaka.github.io/18.06-linear-algebra/)。

## 技术关注

**Go 后端：** API 设计、并发、取消传播和可测试的服务边界。<br>
**AI 开发工具：** 工具执行、会话管理和失败处理。<br>
**正在学习：** 模型服务、延迟与吞吐测量，以及内存取舍。

## 联系

欢迎交流 Go 后端、AI 开发工具和开源协作：[akiwayne24@gmail.com](mailto:akiwayne24@gmail.com)。
