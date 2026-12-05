# 开发罗盘 (navigate-software-development)

`navigate-software-development` 是一个帮你规范 AI 研发流程的技能（Skill），支持 **Codex**、**Claude Code** 及 **Antigravity** 等工具。

核心理念：**先想清楚、说明白，再动手写代码。**

[快速安装](#快速安装) · [工作流与核心机制](#工作流与核心机制) · [使用示例](#使用示例) · [进阶能力](#进阶能力) · [模块总览](#模块总览) · [自检与验证](#自检与验证)

> [!NOTE]
> 本文所有方案前置、三标题格式与用户覆盖规则均以 [SKILL.md 方案输出协议](SKILL.md#方案输出协议本-skill-内部优先) 为唯一权威定义；明确禁止方案或撤销技能时，按该协议的用户覆盖规则执行。

### 它解决什么问题

| 常见痛点 | 开发罗盘的做法 |
| --- | --- |
| ❌ 需求没想清就急着改代码 | ✅ 写前先只读调研，输出 **需求分析 / 开发思路 / 验收标准** |
| ❌ 简单 CRUD 硬套复杂领域建模 | ✅ 复杂度按需分级，DDD / TDD / Git Flow 各自独立按需启用 |
| ❌ 方案写了一堆目录，怎么验全靠猜 | ✅ 每步写明改动范围与核验手段，验收标准非是即否 |
| ❌ 测试写了半天，核心规则和边界没测到 | ✅ Bug 修复与核心规则优先失败测试先行，验证实际状态与副作用 |
| ❌ 踩过的坑和关键决策换个会话就忘 | ✅ 收尾评估有价值暗坑与决策，就地凝聚进项目文档 |

---

## 快速安装

### Codex

```bash
git clone git@github.com:stackJx/navigate-software-development.git ~/.codex/skills/navigate-software-development
```

### Claude Code

```bash
git clone git@github.com:stackJx/navigate-software-development.git ~/.claude/skills/navigate-software-development
```

### Antigravity

- **项目级安装**（团队共享，随仓库自动发现）：
  ```bash
  git clone git@github.com:stackJx/navigate-software-development.git .agents/skills/navigate-software-development
  ```
- **全局安装**（本机跨项目生效）：
  ```bash
  git clone git@github.com:stackJx/navigate-software-development.git ~/.gemini/config/skills/navigate-software-development
  ```

### 多工具共用与更新

多工具同时使用时，克隆一份建立软链接即可；更新已安装版本使用 `pull --ff-only`：

```bash
ln -s ~/.codex/skills/navigate-software-development ~/.claude/skills/navigate-software-development
ln -s ~/.codex/skills/navigate-software-development ~/.gemini/config/skills/navigate-software-development

git -C ~/.codex/skills/navigate-software-development pull --ff-only
```

**调用方式**：在对话中自然描述需求即可触发；也可显式调用（Codex 用 `$navigate-software-development`，Claude Code 用 `/navigate-software-development`）。

---

## 工作流与核心机制

```mermaid
flowchart TD
    A["用户提出任务"] --> Q{"是否满足极简档？<br/>(错字/注释/纯重命名)"}
    Q -- "是" --> S["三项各 1~2 句<br/>免写模块跳过理由，改前仍输出"]
    Q -- "否" --> X["查阅代码与文档<br/>(只读，不跑测试)"]
    X --> R["明确需求与用例"]
    R --> D{"逻辑很复杂，<br/>需要领域设计？"}
    D -- "是" --> DD["轻量建模 (DDD)<br/>(按需 L1~L4，不套全套)"]
    D -- "否" --> P["梳理开发思路与步骤"]
    DD --> P
    P --> T{"核心逻辑或修 Bug，<br/>需要测试驱动 (TDD)？"}
    T -- "是" --> TS["规划复现/回归测试"]
    T -- "否" --> A1["明确可核验的验收标准"]
    TS --> A1
    A1 --> G["输出三项方案给用户<br/>(需求分析 + 开发思路 + 验收标准)"]
    S --> G
    G --> U{"本次授权范围"}
    U -- "只讨论" --> END["方案交付后停止<br/>零文件写入"]
    U -- "仅保存规格" --> DOC["只维护获授权的文档<br/>核对内容后停止"]
    U -- "实施" --> SPEC["按需先保存或更新规格<br/>沿用既有规格或单文件起步"]
    SPEC --> C{"需要运行测试<br/>且用户未禁止？"}
    C -- "是" --> B["有入口时先跑现有测试建基准<br/>无入口则记录基准未验证"]
    C -- "否" --> I["实现并按适用方式核对<br/>(协调模式由子代理编码)"]
    B --> I
    I --> O["对照验收标准记录证据并汇报<br/>+ 沉淀有价值的踩坑经验"]
```

### 两阶段原则

1. **阶段一（只读调研与方案）**：查代码、理需求、写方案。此阶段只看不改，也不跑测试（防止测试产生缓存或修改测试库），更不新建分支、提交或安装依赖。
2. **阶段二（按授权推进）**：用户已要求实施时，发出方案后直接按需维护规格、建立测试基准（仅当需要且未被禁止时）并实施验证；仅存在阻塞性未知项、高风险/不可逆操作或用户要求审批时才暂停确认。仅要求分析/方案时零写入停止；仅要求保存规格时不改代码、不跑测试、不做 Git 写操作。

### 流程分档与用户覆盖

协议生效时，分档只缩放篇幅，不省略三个二级标题；拿不准时取更高一档（与 DDD 的 L0–L4 分级无关）。

| 档位 | 适用条件 | 三项篇幅 |
| --- | --- | --- |
| **极简档** | **同时满足**：单文件；不改变可观察运行行为（错字、注释、文案、纯重命名）；一眼可确认、无需跑测试；不涉权限、数据一致性、并发、迁移、外部契约或依赖版本 | 各 1~2 句（免写 DDD/TDD/Git Flow 跳过理由） |
| **标准档** | 目标明确的 Bug 修复或小功能（可含简单跨模块改动）；无复杂规则、复杂状态流转或跨模块一致性问题 | 各 3~5 条要点（未选用模块各写 1 句跳过理由） |
| **完整档** | 复杂业务规则、复杂状态流转或跨模块一致性；需求不明确，或用户要求详细方案 | 完整展开，配合所需模块 |

- **用户覆盖消歧**：说“直接改 / 别啰嗦 / 搞快点”时按规缩档并保留三标题（完整档 → 标准档，标准档 → 每项 1~3 条要点，极简档不变）；明确“不用写方案 / 别写方案 / 禁止输出方案”或撤销本 Skill 时，彻底不输出方案标题，直接按授权执行；要求“详细方案”时升到完整档。

### 按需模块与知识沉淀

- **领域设计（DDD）**：普通 CRUD 和小脚本跳过；仅在业务规则复杂、状态流转多或跨模块边界不清时做轻量设计（L0–L4）。
- **测试驱动（TDD）**：核心业务规则与可复现 Bug 优先失败测试先行；遵循用户限制（“不新增测试”仍可运行已有测试，“禁止运行测试”则不跑并记录未验证项）。
- **版本控制（Git Flow）**：**仅在用户明确要求**（指定分支规范、提交规范、PR 或合入受保护主干）时启用；“提交一下”是动作指令而非策略声明。
- **知识沉淀**：代码验证通过后，把“离开代码就会遗失、未来还会用到”的暗坑、外部接口约束与架构决策优先写入项目既有文档（`CLAUDE.md`、`AGENTS.md`、`docs/` 等），没有时才新建 `KNOWLEDGE.md`；同主题就地更新合并，不堆流水账。

### 前后两次输出约定

1. **动手前（方案输出）**：在同一条主会话可见回复中依次输出 `## 需求分析`、`## 开发思路`、`## 验收标准`（不可包在代码块/引用块中，不可分条拼接，严禁先改后补）；需求或验收条件实质变化时先暂停受影响写入并重发修订方案。
2. **动手后（结果汇报）**：按 **实施结果**（修改文件与关键调整）、**验收结果**（逐条对照 AC 的证据与未验证项；有规格时附路径与修订版本）、**本次沉淀**（知识库更新位置或跳过理由）和 **遗留与风险** 汇报。

---

## 使用示例

| 场景 | 你可以这样说 | AI 会怎样处理 |
| --- | --- | --- |
| **1. 只讨论 SDD 方案** | “为会员邀请功能梳理轻量 SDD 方案，只在对话讨论需求、思路和验收标准，不写文件也不实施。” | 只读调研后输出三项方案即停止，**零文件写入**，不运行测试。 |
| **2. 修复 Bug（TDD）** | “满 100 减 20 的券在订单正好 100 元时用不了。先理清逻辑和验收标准，补边界测试再修好。” | 先输出标准档三项方案，随后运行现有测试建基准、补失败边界用例（RED）再修复验证（GREEN）。 |
| **3. 复杂业务（DDD）** | “做一套订阅计费，涉及试用期、自动续费和退款。开发前帮我梳理模型、边界与核心规则并出方案。” | 输出完整档方案并按 L1–L4 引入针对性轻量 DDD 建模，仅交付方案时写前停止。 |
| **4. 极简改错字** | “把 README 里的‘限届上下文’改成‘限界上下文’。” | 三项各用 1~2 句直奔改动动作与 diff 核对（免写模块跳过理由），随后直接修改。 |
| **5. 压缩篇幅但仍出方案** | “满 100 减 20 的券正好 100 元用不了，直接改就行。” | 压缩为每项 1~3 条要点，**改前仍输出三标题**，回归测试照常规划执行。 |
| **6. 仅保存规格** | “把满减券修复规格保存到 `docs/specs/coupon.md`，列出 AC 和待实施任务，暂不实现、不跑测试、不改 Git。” | 输出三项后仅创建/更新 `docs/specs/coupon.md` 并核对内容，不动业务代码或测试。 |
| **7. 按既有规格续接** | “继续实现 `docs/requirements/coupon.md` 剩余任务，先核对最新修订、当前 diff 和已有证据再开发验收。” | 先比对规格版本、实际 diff 与旧证据适用性，不盲从旧“已完成”勾选，续接剩余任务。 |

---

## 进阶能力

### SDD 规格与任务追踪

SDD（Spec-Driven Development）让三项方案直接成为实施与验收的全程依据，**不增加第四个必选标题**，也不强制安装新 CLI、拆三件套或增加逐阶段审批。完整规则与模板见 [SDD 指南](references/9-spec-driven-development.md)。

- **按需保存**：小改动留对话即可；跨会话推进、多阶段交付或复杂规则约定按授权保存（优先维护既有规格文档，无约定时默认 `docs/specs/<feature>.md` 单文件起步）。
- **端到端可追溯**：在规格中记录工作项、修订版本、稳定编号 `AC-n` 与任务 `T-n` 对应关系，串联 **AC → 任务 → 实际修改 → 验证证据**；勾选完成不能代替真实验证。
- **变更与接续纪律**：需求实质变化时先标明修订并暂停受影响写入；中断接续时必须同时核对最新用户要求、当前修订、实际文件 diff 与原验证环境是否仍然适用。

### 协调模式（主会话规划验收，子代理编码）

默认模式下主会话可直接编码或按需委派；仅当用户明确要求时启用**协调模式**，并在当前任务后续轮次持续生效直至明确退出。详细分工见 [委派规则](references/6-delegation.md)。

- **职责红线**：协调模式下主会话负责调研、方案、拆分派发、审查 diff/证据和汇报（可跑不改源码的验证）；生产代码、测试、脚本、配置、格式化、返工与冲突解决**全部由实现子代理完成**（一行改动也不例外），严禁主会话写好完整补丁让子代理照贴。代理不可用或失败时报告阻塞，不得自动改由主会话编码。
- **启用与退出话术**：
  - 启用：“本任务使用协调模式，主会话只负责规划和验收，具体编码必须由子代理完成。”
  - 退出：“本任务切回默认模式，主会话可以直接编码。”

<details>
<summary>展开查看子代理接入方式（Claude Code / Codex / Antigravity）</summary>

仓库为 Claude Code 与 Codex 各提供只读分析 `navigator-worker` 与可写实现 `navigator-implementer` 模板（模板文件不会自动注册或修改全局配置，实际权限以运行宿主为准）：

- **Claude Code**：将 [`agents/claude/`](agents/claude/) 软链接到 `~/.claude/agents/`（或项目 `.claude/agents/`），在会话中用 `/agents` 确认已加载：
  ```bash
  mkdir -p ~/.claude/agents
  ln -s ~/.claude/skills/navigate-software-development/agents/claude/navigator-worker.md ~/.claude/agents/
  ln -s ~/.claude/skills/navigate-software-development/agents/claude/navigator-implementer.md ~/.claude/agents/
  ```
- **Codex**：确认当前版本支持自定义代理目录后，复制 [`agents/codex/`](agents/codex/) 到 `~/.codex/agents/`（或受信任项目的 `.codex/agents/`）；若 `spawn_agent` 支持 `agent_type`，可选择 `navigator_worker` / `navigator_implementer`：
  ```bash
  mkdir -p ~/.codex/agents
  cp ~/.codex/skills/navigate-software-development/agents/codex/*.toml ~/.codex/agents/
  ```
- **Antigravity**：支持在会话内按需动态定义并调用子代理，无需预先安装外部模板；协调模式下按 [委派规则](references/6-delegation.md) 传递只读调研或可写实现职责与范围即可，边界设计可参考 [`agents/claude/`](agents/claude/)。

</details>

---

## 模块总览

| 模块 | 何时使用 | 主要产出 |
| --- | --- | --- |
| [需求分析](references/1-requirements-analysis.md) | **必选，按方案输出协议呈现** | 目标范围、使用场景、验收条件、待确认问题 |
| [领域设计](references/2-ddd-design.md) | 业务规则复杂、状态流转多、边界不清时按需引入 | 按 L0–L4 复杂度做轻量建模与场景速查，避免过度设计 |
| [开发思路](references/3-development-planning.md) | **必选，按方案输出协议呈现** | 现状定位、分步实现计划、依赖关系与潜在风险 |
| [测试驱动](references/4-tdd.md) | 修复 Bug、核心业务规则、防回归时按需引入 | 失败测试复现（RED）→ 实现通过（GREEN）→ 重构 |
| [SDD 规格与追踪](references/9-spec-driven-development.md) | 全程以三项方案为依据；跨会话、多阶段或明确要求时保存规格 | 修订版本、AC 与任务对应关系、验证证据、变更与接续记录 |
| [版本控制](references/7-git-flow.md) | **仅在用户明确要求时使用**（分支/Commit/PR/主干保护） | 分支策略、提交规范、合并与评审流程 |
| [知识沉淀](references/8-knowledge-base.md) | **默认开启**，代码验证后评估是否有值得留存的经验 | 更新既有约定文件（`CLAUDE.md`/`AGENTS.md`/`docs/`）或新建 `KNOWLEDGE.md` |
| [走查示例](references/5-worked-example.md) | 不确定方案篇幅与写法时参考 | 常见典型场景示范（只出方案 / 局部 DDD+TDD / 单点 TDD） |
| [子代理委派](references/6-delegation.md) | 默认模式按需委派；协调模式实现必选 | 文件归属、上下文派发、验收与失败阻塞处理 |

<details>
<summary>展开查看仓库目录结构</summary>

```text
navigate-software-development/
├── SKILL.md                           # Skill 主指令与核心协议
├── README.md                          # 项目说明文档
├── CHANGELOG.md                       # 版本更新记录
├── LICENSE                            # 开源许可证 (MIT)
├── agents/
│   ├── openai.yaml                    # Codex 界面配置与默认提示词
│   ├── claude/                        # Claude Code 子代理模板（需接入）
│   │   ├── navigator-worker.md        # 只读分析
│   │   └── navigator-implementer.md   # 可写实现
│   └── codex/                         # Codex 子代理模板（需接入）
│       ├── navigator-worker.toml      # 只读分析
│       └── navigator-implementer.toml # 可写实现
├── references/                        # 详细参考模块（1–9）
└── tests/
    ├── gate-cases.md                  # 门禁自查与人工用例集
    ├── run_gate_cases.py              # claude -p 行为回归脚本（会产生 API 费用）
    ├── test_gate_runner.py            # 判定器离线自检（不调用模型）
    ├── validation-2026-09-29.md       # 0.7.0 历史验证报告
    └── validation-2026-09-30.md       # 0.8.0 SDD 验证报告
```

</details>

---

## 自检与验证

修改规则或判定器后，先运行**离线自检**（使用构造事件、模拟 CLI 与本地进程，不调用模型、不产生费用）：

```bash
python3 -B -m unittest discover -s tests -p 'test_gate_runner.py' -v
```

需要验证模型实际行为时，再在 POSIX 环境用已登录的 `claude` CLI 做串行小样本回归（**会调用模型并产生 API 费用**，默认每次上限 1 美元、出错即停止派发）：

```bash
python3 tests/run_gate_cases.py -c B1 -r 1 -j 1 --max-budget-usd 1 --timeout 120 --label smoke
```

- **自动覆盖与局限**：脚本支持 19 个用例（A1/A2/A4/A5、B1–B6、E1/E3、G6、I1–I3、J1–J3），自动检查写前单条可见三标题、只读/文档写入范围与目标变更；篇幅和知识库写入为软指标，不代替语义、AC 质量、并发与协调模式的人工核查（Shell 判定为保守白名单）。
- **状态与费用口径**：混合 ERROR/SKIPPED 判为 INCOMPLETE，缺少费用字段或超时记为费用未知（`unknown_cost_runs`），不以删样本或报零粉饰结果。详细断言与全部人工用例见 [门禁用例](tests/gate-cases.md)。
- **历史验证边界**：离线自检通过不代表模型行为已验证；分版本验证证据与已知未测项见 [2026-09-29 验证报告](tests/validation-2026-09-29.md) 与 [2026-09-30 SDD 验证报告](tests/validation-2026-09-30.md)。

---

## 资料基础、社区与许可证

- **资料基础**：领域设计参考了 [fuzhengwei/xfg-ddd-skills](https://github.com/fuzhengwei/xfg-ddd-skills) 的思想，去除了语言、框架和目录强绑定限制；需求分析、开发规划与测试驱动整合自通用软件工程实践。
- **版本记录与交流**：更新历史见 [CHANGELOG.md](CHANGELOG.md)；社区交流欢迎前往 [LINUX DO](https://linux.do/)。
- **开源许可**：本项目基于 [MIT License](LICENSE) 开源。
