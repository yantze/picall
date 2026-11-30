# PiCall

PiCall 将 [Pi Durable](https://github.com/earendil-works/pi) 封装为 OpenAI 兼容的 LLM + Search 接口：模型可在一次请求中搜索网页、读取正文并返回带来源的答案，也可接入 Raycast 等兼容客户端。

## 快速开始

需要 Node.js 22.19+，推荐 Node.js 24；本地运行无需构建。在仓库根目录：

```bash
npm ci
npm start
```

打开 http://127.0.0.1:8787，在网页中配置模型网关与搜索服务（Brave、Tavily、Exa、TinyFish、Jina）的 API Key 并保存。默认模型为 `deepseek-flash`；OpenAI 兼容客户端的 Base URL 填 `http://127.0.0.1:8787/v1`。

## 开发与验证

```bash
npm run dev               # 监听文件变化启动本地服务
npm test                  # 共享工具、本地与 Cloudflare 测试
npm run check             # 语法与类型检查
npm run build:cloudflare  # Worker dry-run 构建
```

## 会话数据

会话、任务与索引保存在本地数据目录（默认 `~/.picall`）的 `sessions.sqlite` 与 `index.sqlite` 中；网页「会话历史」可查看记录并继续已完成会话。升级前请停止旧进程并备份整个数据目录，旧版逐会话数据库会在首次启动时自动迁移并保留备份。详见[架构说明](docs/ARCHITECTURE.md)。

## 文档

- 架构与部署：[架构说明](docs/ARCHITECTURE.md)、[部署说明](docs/DEPLOYMENT.md)、[Cloudflare 历史发布记录](apps/cloudflare/LEGACY_DEPLOYMENT.md)。
- 验证与实验：[验证记录](VALIDATION.md)、[研究效率](docs/RESEARCH_EFFICIENCY.md)、[官方来源工具实验](docs/OFFICIAL_SOURCE_BENCHMARK.md)、[分阶段预算实验](docs/STAGED_BUDGET_EXPERIMENT.md)。
- 示例与依赖：[official-source-tools.json](docs/examples/official-source-tools.json)、[official-source-benchmark.json](docs/examples/official-source-benchmark.json)、[staged-budget-benchmark.json](docs/examples/staged-budget-benchmark.json)、[第三方与依赖](THIRD_PARTY.md)。

## 许可

MIT，见 [LICENSE](LICENSE)。欢迎通过 [GitHub Issues](https://github.com/yantze/picall/issues) 反馈问题；提交前请运行 `npm test` 和 `npm run check`。
