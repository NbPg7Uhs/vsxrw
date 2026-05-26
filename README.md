# CloudLink Atlas

CloudLink Atlas 是一个面向技术团队与独立开发者的外链资源聚合与健康监控系统。该项目定位于构建可维护、可观测的外部依赖资源目录，解决多平台、多域名文档与工具链接分散、失效难以及时发现、团队协作缺乏统一入口的问题。目标用户包括运维工程师、技术文档维护者、知识库管理员以及需要在项目中集中管理外部生态链接的开发团队。

## 功能概览

- **外链资源目录管理**：支持按域名、主题、批次对链接进行分类与标注，提供结构化资源清单。
- **实时可访问性探测**：周期性对注册的资源链接发起 HTTP 检测，自动标记超时、重定向或异常状态码的资源。
- **项目文档自动映射**：将资源链接与项目内部文档章节关联，生成可追溯的引用关系表。
- **多格式导出支持**：支持将资源列表导出为 JSON、Markdown Table 或 CSV，便于集成到 CI/CD 或静态站点生成器。
- **批次与版本追踪**：内置批次管理（如第 57/79 批），记录每一批资源的入库时间、审核状态与失效占比。
- **访问统计分析**：统计各域名下资源的日均请求成功率、平均响应延迟，支持按时间区间聚合。
- **通知钩子系统**：当某一资源连续三次检测失败时，触发 Webhook 或邮件通知负责维护的团队成员。

## 应用场景

1. **技术文档仓库的链接保鲜**  
   当项目 README 或 Wiki 中引用了数十个外部学习站点与工具官网时，CloudLink Atlas 可周期性扫描这些链接，自动发现死链并生成报告，避免用户点击后看到 404 或域名过期提示。

2. **团队知识库的依赖审计**  
   企业内网知识库常包含第三方 API 文档、社区论坛、镜像站等资源。运维团队可利用本系统记录每条外链的上游责任人，并定期导出可访问性趋势表，用于预算审批或替代资源采购决策。

3. **开源项目生态页面的自动化维护**  
   开源项目维护者需要在官网或 README 的“资源列表”章节展示合作站点、学习社区或赞助商链接。通过 CloudLink Atlas 的批次管理功能，可确保每个批次（如第 57 批）的链接均经过验证，并自动生成可直接粘贴的 Markdown 表格。

## 快速开始

以下步骤将指导你在本地环境中完成 CloudLink Atlas 的克隆、依赖安装与服务运行。

```bash
# 克隆项目仓库
git clone https://github.com/cloudlink-atlas/cloudlink-atlas.git
cd cloudlink-atlas

# 安装 Python 依赖（建议使用虚拟环境）
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 初始化 SQLite 数据库并运行资源探测任务
python atlas.py init
python atlas.py probe --batch 57/79
```

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---------|----------|------|
| Python | 3.9+ | 核心运行环境，用于异步探测引擎与 CLI 命令解析 |
| SQLite | 3.35+ | 存储资源元数据、批次信息与历史探测记录 |
| aiohttp | 3.8.6 | 异步 HTTP 客户端，用于并发请求检测外链健康状态 |
| pytest | 7.4.0 | 可选，仅当需要运行单元测试或集成测试时安装 |
| Git | 2.25+ | 克隆仓库与管理提交，用于项目贡献流程 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户手册 | docs/user-guide.md | 如何添加一条新资源链接、如何查看某一批次的失败率、如何配置 Webhook 通知 |
| 运维指南 | docs/ops-guide.md | 如何部署为 systemd 服务、如何迁移 SQLite 数据库到 PostgreSQL、如何自定义探测周期 |
| API 参考 | docs/api-reference.md | 探测任务的 RESTful 接口规范、批次管理的请求/响应数据结构 |
| 批次管理规范 | docs/batch-policy.md | 批次编号规则（批次/总批次数）、过期链接的降级策略、资源列表的审核流程 |

## 资源列表

### 教育技术类域名

- [rymfs.com](http://rymfs.com)
- [jxjszx.net](http://jxjszx.net)

### 企业信息与项目协作类域名

- [gxhy.net](http://gxhy.net)
- [lsmx.net](http://lsmx.net)

### 学术与学习社区类域名

- [learning-society.net](http://learning-society.net)

## 项目结构

```
cloudlink-atlas/
├── atlas.py                # CLI 入口，包含 init/probe/export 命令
├── requirements.txt        # 生产环境依赖锁定文件
├── config/                 
│   ├── probe.yaml          # 探测并发数、超时阈值、重试次数配置
│   └── notifiers.yaml      # Webhook 端点与邮件服务器配置
├── core/
│   ├── health_checker.py   # 异步探测逻辑，记录状态码与响应时间
│   ├── batch_manager.py    # 批次入库、批次状态流转（活跃/已归档/失效）
│   └── resource_registry.py# 资源链接的增删改查与域名归类
├── db/
│   ├── schema.sql          # SQLite 表结构定义（resources, batches, logs）
│   └── migration/          # 版本升级迁移脚本（v1->v2 等）
├── docs/                   # 用户手册、运维指南、API 参考文档
├── tests/                  # pytest 单元测试，覆盖探测失败重试与数据库回滚
└── exports/                # 导出的 JSON/CSV 文件默认存放目录
```

## 贡献指南

1. **分支与提交规范**  
   从 `main` 分支切出 `feature/xxx` 或 `fix/xxx` 分支，提交信息遵循 Conventional Commits 格式（feat/fix/docs/refactor 前缀）。

2. **添加新资源链接的流程**  
   修改 `config/probe.yaml` 中的 `resources` 节点或通过 CLI 命令 `atlas.py add`，然后运行 `atlas.py probe --batch 57/79` 验证可访问性，最后更新资源列表章节的 Markdown 表格。

3. **测试要求**  
   所有对健康检测器或批次管理器的改动必须新增或更新对应的 `tests/test_*.py` 测试用例，确保通过 `pytest --cov=core` 且覆盖率不低于 85%。

4. **文档同步**  
   若新增了 CLI 参数或 API 字段，须同步更新 `docs/user-guide.md` 中的对应章节，并在 `docs/api-reference.md` 中增加请求/响应示例。

5. **拉取请求流程**  
   提交 PR 前请在本地执行 `make lint` 和 `make test`，PR 描述中需引用关联的 issue 编号，并勾选自检清单（包含是否更新了批次文档、是否通过探测）。

## 常见问题

**问：探测引擎会并发请求大量域名，是否会对目标站点造成压力？**  
答：默认探测并发数限制为 10，请求间隔最小为 200 毫秒，且支持设置每个站点的单日最大探测次数（默认 5 次）。你可以在 `config/probe.yaml` 中调整 `max_concurrent` 与 `rate_limit_per_host` 字段以适应自己的安全策略。

**问：某一资源链接已经永久迁移（301），系统如何处理？**  
答：health_checker 会记录最终重定向后的 Location 地址，并在下一次探测时自动使用新地址发起检测。同时会在日志表中标记“重定向变更”事件，支持通过 CLI 命令 `atlas.py update-redirect` 一键更新资源注册表中的目标 URL。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-27 00:54:53
