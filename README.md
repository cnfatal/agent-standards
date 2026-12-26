# agent-standards

跨项目工程规则与专项工作流技能包，面向 Antigravity、Codex、Claude Code 等现代 Agent 工具。

## 分层设计

日常设计与编码思想全部放入 `rules/` 常驻加载，避免依赖模型主动触发技能；`skills/` 仅保留 3 个低频专项工作流，做到零重复、单一权威。具体项目规则优先于通用规则，冲突时显式说明并按实际约束收敛：

| 层级           | 目录                 | 加载机制               | 职责                                                                  |
| -------------- | -------------------- | ---------------------- | --------------------------------------------------------------------- |
| 常驻工程规则   | `rules/AGENTS.md`<br>`rules/design.md`<br>`rules/coding.md` | Always-on 常驻 | 总纪律与需求/安全判断、完整设计思想与工作流、日常编码纪律与交付前自查 |
| 语言与框架规则 | `rules/{go,typescript,react}.md` | 按文件 `glob` 自动触发 | Go / TypeScript / React 完整编码规则（含选项、排版、检查与迁移）    |
| 专项工作流技能 | `skills/*/SKILL.md`  | 按任务意图单跳加载     | 3 个低频专项单文件技能（并发与持久化状态、行为测试、文档边界）        |
| 备选规范草稿   | `drafts/`            | 正式文档（按需整理）   | 存放日常随时记录的备选规范 `drafts/candidate-rules.md`，集中整理后入正式层 |
| 项目规范       | 目标仓库 `AGENTS.md` | 工作区逐级自动发现     | 项目入口、命令、架构与业务规则                                        |

## 文件索引

### Rules (`rules/`)

- [rules/AGENTS.md](./rules/AGENTS.md) — 常驻总纪律（伴生规则与专项技能路由、备选规范捕获、需求判断、安全推理、代码/文档语言与提交规范）。
- [rules/design.md](./rules/design.md) — 常驻设计规范（`trigger: always_on`；三句总纲、标准/复用优先、深度模块与删层检验、唯一主流程与单向数据流、**声明式设计与水平触发收敛**、四层单向依赖与机制/策略边界、务实泛化、协议/存储/序列化边界、设计工作流与 5 条审查问题）。
- [rules/coding.md](./rules/coding.md) — 常驻编码纪律（`trigger: always_on`；先溯源复用再手写、禁止领域内防御编程与配置 schema 归一化、根因修复/构造不变量/对称生命周期/干净取消传播、语义命名与联动清理、**交付前强制三遍自查**）。
- [rules/go.md](./rules/go.md) — Go 完整编码规则（触及 `**/*.go` / `**/go.mod` 自动触发，含导出面、包组织、依赖装配、变长选项、排版风格、完成检查与支持版本迁移）。
- [rules/typescript.md](./rules/typescript.md) — TypeScript 编码规则与边界投影（触及 `**/*.ts` / `**/*.tsx` / `**/*.mts` / `**/*.cts` 自动触发）。
- [rules/react.md](./rules/react.md) — React 编码规则（触及 `**/*.tsx` / `**/*.jsx` 自动触发）。

### Skills (`skills/`)

每个 Skill 为独立单文件专项单元，仅在涉及对应专项时加载，与常驻规则零重复：

- [state-and-concurrency](./skills/state-and-concurrency/SKILL.md) — L0–L3 一致性分级、确定性外部唯一键、业务条件写、版本令牌归属、Claim-First Saga、Watch 数据库索引与防自触发退避。
- [behavior-testing](./skills/behavior-testing/SKILL.md) — 行为测试、独立语义预言机、可执行约束（反 echo-test 唯一权威）与回归复现。
- [documentation](./skills/documentation/SKILL.md) — 代码作为权威设计记录、调用方 `README.md` 与 `TESTING.md` / `DESIGN.md` 边界及写作风格禁句表。

### Drafts (`drafts/`)

- [drafts/candidate-rules.md](./drafts/candidate-rules.md) — 日常开发中随时记录的跨项目备选规范，定期集中评审后合入 `rules/` 或 `skills/`。

## 安装方式

### Antigravity（推荐：原生 Plugin 挂载）

将本仓库软链到 Antigravity 全局插件目录即可直接生效（热更新，且可被 `agy plugin list` / `enable` / `disable` 管理）：

```bash
ln -s /path/to/agent-standards ~/.gemini/config/plugins/agent-standards
```

一条软链同时加载全部 6 条 `rules/`（3 条 `always_on` + 3 条 `glob`）与 3 个专项 `skills/`，并通过以下两条命令验证：

```bash
agy plugin validate /path/to/agent-standards --strict
agy plugin list
```

### Codex

1. 将 `~/.codex/AGENTS.md` 软链到 `<repo>/rules/AGENTS.md`（其中已明确指引同级 `design.md`、`coding.md` 及语言规则）；如希望 Codex 启动即一次性内联三份常驻规则，也可将三者合并写入 `~/.codex/AGENTS.md`：

```bash
ln -sfn /path/to/agent-standards/rules/AGENTS.md ~/.codex/AGENTS.md
```

2. 将 `<repo>/skills/*` 逐个软链至 `~/.codex/skills/`。

### Claude Code

- 将 `<repo>/rules/AGENTS.md` 软链到 `~/.claude/CLAUDE.md`，并将 `<repo>/rules/design.md`、`<repo>/rules/coding.md` 软链到 `~/.claude/rules/`，将 `<repo>/skills/*` 软链到 `~/.claude/skills/`。
- 若同时将 `rules/{go,typescript,react}.md` 挂载到 `~/.claude/rules/`，需注意 Claude Code 按 `paths:` frontmatter 过滤文件模式，未声明 `paths:` 的规则会按常驻规则加载。

## 演进规则

- 本仓库只收录**跨项目通用**的工程纪律与技能；组织或项目特有约束（如具体持久化框架约定）写入对应仓库的 `AGENTS.md` 或模块 `README.md`。
- 每次设计和写代码都要用到的核心思想直接写入 `rules/design.md` 或 `rules/coding.md` 常驻；仅低频专项方法论保留在 `skills/`，避免同一条原则在 `rules/` 和 `skills/` 两头复述。
- 新增语言或框架规则时，在 `rules/` 中新建小写 Markdown 文件并声明精确 `trigger: glob` frontmatter。
- 每个 Skill 保持单文件自包含，避免拆出必须二次跳转才能生效的 `references/`；提交信息遵循 `docs: <变更摘要>`。
