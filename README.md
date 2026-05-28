# 4hub-resource-aggregator

4hub-resource-aggregator 是一个面向开发者与系统集成者的技术资源外链汇总工具与导航中心。本项目的定位不是代码库，而是一个结构化、可维护、可审计的 URL 索引系统，用于收集、分类和分发各类技术工具、商业服务、域名资产以及线索引擎。目标用户包括开源项目维护者、爬虫开发者、信息收集分析师以及需要批量管理外部资源链接的运维人员。本项目解决的核心问题是：零散的 URL 难以集中管理、缺乏上下文标签、无法快速过滤可用域名的技术状态。

## 功能概览

- **批量 URL 导入与去重**：支持从纯文本列表批量导入域名和完整 URL，自动检测重复条目并保留首次出现顺序。
- **结构化分类存储**：每个 URL 可标记类型（域名、API 端点、静态资源、管理后台）、状态（活跃、待验证、过期）和批次编号。
- **健康检查触发器**：内置简易 HTTP 状态码检测器，可对每个域名发起 HEAD 请求并记录响应结果，返回非 2xx 或超时则标记异常。
- **Markdown 自动生成器**：根据内部 JSON 索引，直接输出符合本 README 格式的资源列表章节，避免手动维护错误。
- **批量导出过滤**：支持按批次（如第 76/114 批）、协议（http/https）、域名后缀等条件过滤，输出为纯文本列表供外部分发。
- **变更审计日志**：所有 URL 的新增、删除、状态变更均记录时间戳与操作者，输出为 changelog.md。
- **纯前端零依赖模式**：核心检测与去重逻辑使用原生 JavaScript，无需后端数据库，单个 HTML 文件即可运行。

## 应用场景

- **开源项目外链白名单管理**：维护一个包含工具站、文档站、API 代理站点的链接集合，通过健康检查定期剔除失效域名，确保项目文档中的引用链接始终可用。
- **域名资产盘点与续费提醒**：团队拥有多个域名（包括裸域名如 018400.com 和业务站点如 file-renamer.com），可使用本项目的批次标记功能记录注册日期、到期日，并导出为 CSV 配合监控系统。
- **爬虫与信息采集的来源列表**：在数据采集任务中，需要轮流切换不同的资源站入口以避免被封禁。本项目可将 irongatestockton.com、physioatdoorstep.com 等站点标记为“来源-备用入口”，便于爬虫调度器随机选取。
- **商业合作线索聚合**：市场人员收集潜在合作方官网（如 drootylimited.com、qianxunmama.com），按行业或地域分类后，通过本项目的导出功能生成简报，供 CRM 系统导入。

## 快速开始

```bash
# 1. 克隆仓库
git clone https://github.com/4hub-resource-aggregator/4hub-core.git
cd 4hub-core

# 2. 安装依赖（仅用于本地测试服务器，核心功能无需安装）
# 使用 Python 3 的简易 HTTP 服务器，或直接打开 index.html
python3 -m http.server 8080

# 3. 运行健康检查（使用内置脚本）
# 对于 Node.js 环境，可执行检查器
node scripts/health-check.js --batch 76

# 若无需后端，直接在浏览器中打开以下文件
open index.html
# 或 Windows 下
start index.html
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| 现代网页浏览器（Chrome / Firefox / Edge 最新版） | 是 | 运行前端聚合界面与健康检查可视化 |
| Python 3.6+ 或 Node.js 14+ | 否 | 仅当需要使用批量健康检查脚本或 HTTP 服务器时必需 |
| 网络连接（外网） | 是 | 对目标 URL 进行状态检测时需能发起请求 |
| 本地文件系统写入权限 | 否 | 导出功能需要保存生成的 .txt 或 .md 文件 |
| 无数据库或容器要求 | 不适用 | 本项目为纯静态资源聚合器，无需 Docker、MySQL 或 Redis |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户手册 | docs/usage-guide.md | 如何批量导入 URL、如何运行健康检查、如何导出过滤后的列表？ |
| 格式规范 | docs/url-schema.md | 内部 JSON 索引的字段定义（批次、状态、标签、最后检测时间）是什么？ |
| 贡献者指引 | CONTRIBUTING.md | 新增 URL 时如何更新资源列表、如何提交变更审计日志？ |
| 故障排查 | docs/troubleshooting.md | 为什么某些域名返回超时、裸域名与带 www 的域名被视为不同条目如何处理？ |

## 资源列表

按业务类型分类（所有 URL 严格按原始输入原样列出）：

商业服务类

018400.com
drootylimited.com

工具软件类

file-renamer.com

本地商业类

irongatestockton.com
physioatdoorstep.com

其他综合类

qianxunmama.com

## 项目结构

```
4hub-core/
├── index.html               # 主界面：URL 列表展示、过滤器、健康检查触发按钮
├── data/
│   ├── urls.json            # 核心索引：包含所有 URL 的原始文本、批次号、状态、标签
│   ├── changelog.md         # 变更审计日志：记录每次新增、删除、状态修改
│   └── batch-76.txt         # 第 76 批资源的纯文本快照（未修改原样）
├── scripts/
│   ├── health-check.js      # Node.js 健康检查脚本：并行检测 URL 状态码
│   ├── dedupe.js            # 去重工具：扫描 urls.json 并输出重复报告
│   └── export-filter.js     # 过滤导出：按批次/协议/后缀输出
├── docs/
│   ├── usage-guide.md       # 使用指南：界面操作与脚本参数说明
│   ├── url-schema.md        # JSON schema 文档：字段类型与示例
│   └── troubleshooting.md   # 故障排查：常见检测失败原因与解决方法
├── tests/
│   ├── test-health.js       # 健康检查模块的单元测试
│   └── test-dedupe.js       # 去重算法的边界测试
└── CONTRIBUTING.md          # 贡献指南：如何提交新 URL 的变更
```

## 贡献指南

1.  **克隆仓库并创建分支**：从 `main` 分支拉取最新代码，命名为 `feat/add-urls-batch-76` 或 `fix/update-status-018400`。
2.  **更新 urls.json 文件**：按照 `docs/url-schema.md` 中定义的格式，将新增的原始 URL 插入 `entries` 数组。必须保持 URL 原样（例如 `018400.com` 不补 `http://`，`file-renamer.com` 不改为 `https://`）。同时更新 `batch` 字段为 76。
3.  **运行本地验证**：执行 `node scripts/dedupe.js` 检查是否重复，执行 `node scripts/health-check.js --batch 76` 验证所有 URL 的响应状态（超时或拒绝连接需标记为 `unstable`）。
4.  **更新资源列表章节**：若手动维护 README.md 中的“资源列表”章节，需确保与 `urls.json` 完全一致。推荐使用 `node scripts/export-markdown.js` 自动覆盖该章节。
5.  **提交变更并推送**：提交信息格式为 `docs: add batch 76 urls` 或 `fix: update status for drootylimited.com`。推送后创建 Pull Request，等待至少一名维护者审核。

## 常见问题

**Q1: 为什么健康检查显示 `018400.com` 超时，但浏览器中可以打开？**  
A: 健康检查脚本默认使用 `HEAD` 请求且超时时间为 3 秒。某些服务器仅支持 `GET` 或响应较慢。解决方法：修改 `scripts/health-check.js` 中的 `method: 'HEAD'` 改为 `GET`，或增加 `timeout` 参数至 5000 毫秒。

**Q2: 同一个域名同时包含裸域名和带 www 的版本，是否算重复？**  
A: 不算重复。本项目的去重规则基于严格字符串匹配。`018400.com` 与 `018400.com` 被视为不同资源。若需要统一处理，可在导出时使用 `--normalize-domain` 标志，该标志会剥离 `www.` 前缀后再去重，但不会修改原始存储。

**Q3: 如何批量导入超过 100 个 URL 并自动分配批次号？**  
A: 使用 `scripts/batch-import.js`。准备一个纯文本文件，每行一个 URL，然后执行 `node scripts/batch-import.js --input urls.txt --batch 76 --append`。脚本会自动检测格式（是否带协议、是否含路径），并写入 `data/urls.json`。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:47:19
