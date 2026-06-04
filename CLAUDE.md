# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目意图(本 fork 特有)

这是 QwenPaw(上游 `agentscope-ai/QwenPaw`,前身 CoPaw)的个人 fork。**目标是把它改造成符合自己需求的 agent,不必拘泥上游原有约定。** 工作分支为 `mtl`(非 `main`)。

含义:
- 当改造意图与上游设计冲突时,优先满足改造目标——可以删除/重写上游功能,不必为兼容上游而保留迁移层或开关。
- 但**改动前先理解原有机制**(尤其下面的 mixin 职责链、队列路由、安全拦截这些会"静默失效"的地方),避免误删导致链路断裂。
- 详细的逐模块研究笔记在本机 `~/claude_chat/learn-QwenPaw/`(8 章,含 file:line 引用),不在仓库内但可参考。

## 常用命令

从源码本地启动见 `docs/LOCAL_DEV.md`(已验证流程)。要点:

```bash
# 安装(uv venv 默认不带 pip,必须用 uv pip)
uv venv .venv                                    # 需 Python 3.10–3.13
uv pip install --python .venv/bin/python -e ".[dev,full]"

# 前端(改 console/ 后必须重新 build + 拷贝,否则 Web UI 不更新)
cd console && npm ci && npm run build && cd ..
cp -R console/dist/. src/qwenpaw/console/

# 初始化 + 启动(--accept-security 才能在无 TTY 下非交互完成)
.venv/bin/qwenpaw init --defaults --accept-security
.venv/bin/qwenpaw app                             # http://127.0.0.1:8088/
```

测试(Makefile,内部用 `python -m pytest`,需在激活的 venv 内):

```bash
make test              # 全量
make test-unit         # 仅 unit
make test-contract     # 接口契约测试(渠道一致性)
make test-integration  # 集成
make quick             # tests/unit -x -q 快速反馈
make coverage-full     # 覆盖率(注意 fail_under=30,非 80)
make check-contracts   # scripts/check_channel_contracts.py 校验所有渠道契约

# 单个测试
.venv/bin/python -m pytest tests/unit/channels/test_base_core.py::test_xxx -v
# 按 marker 跑 PR 冒烟门禁
.venv/bin/python -m pytest -m p0
```

Lint/format 走 pre-commit(black + flake8 + mypy + pylint + prettier):

```bash
pre-commit run --all-files     # black 行宽 79;flake8 见 .flake8(忽略 F401/F403/W503/E731)
```

## 架构大图

一句话:**FastAPI 服务把多个聊天渠道的消息汇入统一队列,路由到基于 AgentScope `ReActAgent` 扩展的 `QwenPawAgent`;agent 能力由动态加载的 Skill 决定,每步工具调用受多层安全拦截。**

消息主链路(改任何一环前先读懂全链):
```
channels/* (BaseChannel 子类)
  → ChannelManager(跨线程 call_soon_threadsafe 入队)
  → UnifiedQueueManager [键=(channel, session, priority)]  # 跨会话并行 + 同会话串行 + 控制命令插队
  → TaskTracker(单生产/多订阅 + buffer 回放)
  → DynamicMultiAgentRunner(按 ContextVar agent_id 路由)
  → MultiAgentManager.get_agent → Workspace(懒加载)
  → AgentRunner.query_handler(命令 / mission / 普通 分流)
  → QwenPawAgent ReAct 循环 → 流式 Event → renderer 按渠道风格渲染 → 发回
```

关键源文件定位:
- `src/qwenpaw/cli/main.py` — CLI 入口(`LazyGroup` 懒加载子命令)
- `src/qwenpaw/app/_app.py` — FastAPI 工厂,**两阶段 lifespan**(同步快启动 + 后台异步起 Agent)
- `src/qwenpaw/app/channels/base.py` — `BaseChannel` 契约;`console/channel.py` 是最小范例
- `src/qwenpaw/app/runner/runner.py` — `query_handler` 主流程
- `src/qwenpaw/agents/react_agent.py` — `QwenPawAgent` 核心(ReAct 循环、工具注册、hook 绑定)
- `src/qwenpaw/agents/skill_system/` — Skill 三层(Hub 远程市场 / Pool 本地 / Workspace 启用)→ 解析成工具
- `src/qwenpaw/security/tool_guard/` + `agents/tool_guard_mixin.py` — 工具拦截
- `src/qwenpaw/providers/provider_manager.py` + `agents/model_factory.py` — 模型实例化与计费包装

### Mixin 职责链(最易踩坑)

`QwenPawAgent` 的 MRO:`QwenPawAgent → CodingModeMixin → ToolGuardMixin → ReActAgent`。每个 mixin 覆盖的 `_acting` / `_reasoning` **必须 `await super()`**,任一层漏掉会断链,导致安全拦截或 coding 模式静默失效(`react_agent.py` 顶部有注释)。新增 mixin 同理。

### 模型层装饰器分层

`真实 ChatModel → TokenRecordingModelWrapper(计费,内层)→ RetryChatModel(重试/限流,外层)`。28+ provider 多数共用 `OpenAIProvider`(OpenAI 兼容端点),差异靠 `ProviderInfo` 字段配置化,不需新代码;本地模型(llama.cpp)伪装成 `127.0.0.1/v1` 也复用 `OpenAIProvider`。

### 配置两层

`config.json`(根,只存 agent 引用 + 全局 channels/mcp/tools/security)+ `workspace/agent.json`(每 agent 完整 profile,`active_model` 覆盖全局)。加载用 mtime 缓存;`AgentConfigWatcher` 是 **2s 轮询**(非 inotify),且只对 `channels`/`heartbeat` 两段算 hash 才触发 reload。

### 安全模型

是"个人助手信任模型",不是多租户对抗:认证后的调用方都视为可信运营者,**Skill 属于可信计算基**(装 skill = 授予本地代码同等信任)。真正防线是模型外的确定性检查点:ToolGuard(`_acting` 拦截,4 级 STRICT/SMART/AUTO/OFF)、SkillScanner(8 类签名静态扫描)、SecretStore(Fernet 加密)、渠道层 AccessControl。容错优先(fail-open + 记录),但 `denied_tools`/`auto_denied_rules` 是硬性拒绝。

## 易混淆点 / 上游遗留

- **数据目录是 `~/.copaw/`(非 `~/.qwenpaw/`)**,密钥在 `~/.copaw.secret` — 改名遗留,代码里大量 `copaw-*`/`COPAW_*` 兼容。
- **`anyio` 固定 `<4.13.0`** — 4.13.0 有忙等待/getpid 风暴(上游 #2632),勿升级。
- **`market/` 是技能/Agent 市场,不是模型 provider 目录** — 内容源 clawhub/modelscope/aliyun,与 `providers/` 完全两套体系。
- **`RoutingChatModel`(本地/云双槽路由)已搭骨架但未接线** — `llm_routing.enabled` 默认 False,`create_model_and_formatter` 未用它。想做智能路由从这里切入。
- **SkillScanner 未强制接入安装流程** — 扫描引擎完整但安装钩子未自动调用 `scan_skill`,目前靠 config/API 驱动。
- 覆盖率门槛实际是 `fail_under=30`,不是常见的 80。
