# 拍办开发指南

[安装与启动](README.md#快速开始) · [后端开发指南](apps/api/README.md)

在 macOS 上，可用 `python3 tools/dev-services.py start` 同时托管前后端。

## 从本地发布成果

在本地终端登录，按提示选择身份。`recent` 只列出候选文件。如果由 Codex 在非交互环境中运行，需在 `login` 后加上 `--account` 并指定身份名称或 ID。

```bash
python3 tools/accord_share.py login
python3 tools/accord_share.py recent . --limit 12
```

确认要共享后，把示例路径换成成品路径。`publish` 只会把指定文件放入团队工作池。

```bash
python3 tools/accord_share.py publish path/to/result.md
```

## 项目结构

- `apps/web/` 使用 React、TypeScript、Vite 和 Tutti UI System 构建工作台。
- `apps/api/` 使用 FastAPI 和 SQLite，负责资料权限、协作流程和模型调用。详见 [Python 后端开发指南](apps/api/README.md)。
- `tools/` 提供本地服务、成果共享和验收工具。
- `docs/` 收录产品设计、实施计划和路演材料，包括[创新探索实施与验收记录](docs/产品规划/2026-09-05-007-独立探索与集中收束工作流-实施计划.md)。
- `harness/` 收录协作规范和文档索引。

为兼容已有配置，代码目录、数据库表和服务标识保留 `accord`。

## 开发检查

```bash
PYTHONPATH=apps/api:apps/api/tests .venv/bin/python -m unittest discover -s apps/api/tests -q
npm run typecheck
npm run build
npm run check:ui
```
