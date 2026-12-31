# Agent Reach 项目指引

## 项目定位

- Agent Reach 是 Python CLI 和库，为 AI Agent 提供互联网搜索与读取能力；核心定位是安装、诊断、配置和调用渠道工具的 glue layer，不重写上游工具。
- 官方仓库：`https://github.com/Panniantong/Agent-Reach`；许可证 MIT；当前版本以 `pyproject.toml` 为准（本分支为 1.6.3）。
- 支持 Python 3.10 及以上版本。

## 常用命令

```bash
python -m venv .venv
.venv/bin/pip install -c constraints.txt -e ".[dev]"
.venv/bin/agent-reach version
.venv/bin/agent-reach doctor --text
.venv/bin/agent-reach channels
.venv/bin/pytest tests/ -v
.venv/bin/ruff check agent_reach tests
```

- `bash test.sh` 会创建隔离环境、安装依赖、运行 CLI 冒烟检查和完整测试套件。
- 新增或修改渠道时，按 `CONTRIBUTING.md` 的流程做渠道实测：`agent-reach add <channel>`（可选或实验渠道）、按需 `agent-reach login <channel>`，然后运行 `agent-reach check <channel> --text`。

## 目录与架构

- `agent_reach/cli.py`：命令行入口，委托给 `agent_reach/runtime/cli.py`。
- `agent_reach/runtime/`：命令执行、调度、状态、浏览器会话和工具管理。
- `agent_reach/channels/`：各平台渠道实现；渠道在 `channels/__init__.py` 注册。
- `agent_reach/backends/`：渠道使用的后端适配。
- `agent_reach/config.py`：配置管理。
- `agent_reach/skill/`：随仓库提供的 Agent Reach Skill 和参考文档。
- `tests/`：pytest 测试。
- `constraints.txt`：开发与 CI 使用的依赖版本约束。

## 实现约定

- 使用 Python 3.10+ 和类型标注；遵循 Ruff 配置（目标版本 py310，行宽 100，启用 E、F、I）。
- 渠道是 `agent_reach/channels/` 中的 `Channel` 子类，在 `channels/__init__.py` 注册。按现有渠道契约实现名称、描述、URL 路由和 actions；actions 的 backends 按优先顺序配置，并遵循现有可重试错误回退逻辑。
- 后端返回通过 `make_item(...)` 构造的条目；失败使用 `ReachError` 和已有错误码，不自行发明不兼容的结果结构。
- 日志使用 loguru；终端输出遵循现有 CLI 实现。
- 所有渠道运行数据放在 `~/.agent-reach/`；不要安装全局工具，工具声明放在 `runtime.tools.TOOLS`。
- 提交信息使用英文，格式采用 `type(scope): message`；一次提交聚焦一件事。

## 安全与协作规则

- 不读取个人浏览器 Cookie 数据库，也不替用户登录。只有用户明确授权时，才可从指定 Browser Bridge 配置或本地状态文件进行一次、限定站点的登录态导入；不要保留长期导出授权或暴露凭据值。
- 不修改接入的上游开源项目源码；Agent Reach 负责路由和调用公开 API/CLI。
- 代码改动使用新分支，通过 PR 合并到 `main`；不要直接推送到 `main`。
- 提交前运行 `pytest` 和 `ruff check agent_reach tests`。依赖范围变更时同步更新 `constraints.txt`，并按 `CONTRIBUTING.md` 运行 pytest、Ruff 和 mypy。
- 设计文档、实施计划、验证报告和使用说明使用中文；代码标识符、命令、API 字段和值保留原文。
