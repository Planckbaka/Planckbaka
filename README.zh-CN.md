# Wayne Aki

**Go 后端工程师 · AI 开发工具**

我使用 Go 构建后端服务和开发工具，目前关注 Coding Agent 运行时中的工具执行、会话持久化和协议兼容性。我也使用 Python，并在学习模型服务和推理性能分析。

[English](README.md) · [博客](https://high-end-portfolio.1229773363.workers.dev/) · [邮箱](mailto:akiwayne24@gmail.com) · 中国上海

## 正在构建：pi-go

[pi](https://github.com/earendil-works/pi-mono) 的 Go 移植项目。目标是在提供 Go 接口的同时，对齐上游 Coding Agent 的工作流和会话行为。

- **Agent 运行时：** CLI 入口和编码工作流中的 Agent／工具循环。
- **会话生命周期：** 持久化会话树、会话续接和 HTML 导出。
- **协议接口：** JSONL RPC 和 CBOR 会话协议的 Go 客户端。
- **兼容性工作：** 离线回归样本，以及记录支持范围和已知差异的兼容性清单。

**开发中 · 源码仓库目前私有。** 扩展、包管理、部分终端 UI 和云端认证仍未完成。离线测试不能证明真实模型服务的可靠性。

[阅读项目概览 →](docs/pi-go.md)

## 开源贡献精选

以下三个 PR 均已合并到 Gin 生态：

- **[Gin #4453：集成测试可靠性](https://github.com/gin-gonic/gin/pull/4453)**<br>
  使用带指数退避的服务就绪检查替换固定启动等待，并补充重建 404 中间件链的测试。
- **[Gin website #363：上传示例一致性](https://github.com/gin-gonic/website/pull/363)**<br>
  调整中文单文件上传示例，让 `SaveUploadedFile` 使用已声明的目标路径变量。
- **[Gin website #359：中文编码文档](https://github.com/gin-gonic/website/pull/359)**<br>
  翻译编码指南，涵盖 JSON 库选项、构建标签和 CPU 要求。

## 技术关注

**Go 后端：** API 设计、并发、取消传播和可测试的服务边界。<br>
**AI 开发工具：** 工具执行、会话管理和失败处理。<br>
**正在学习：** 模型服务、延迟与吞吐测量，以及内存取舍。

我重视清晰的设计取舍、可复现的测试，以及帮助读者理解和运行项目的文档。

## 联系

我在 [Planck's Space](https://high-end-portfolio.1229773363.workers.dev/) 记录工程笔记。欢迎交流 Go 后端、AI 开发工具和开源协作：[akiwayne24@gmail.com](mailto:akiwayne24@gmail.com)。
