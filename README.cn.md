# 47powers

[English](README.md) · **简体中文**

个人 AI Agent Skill 收集仓库，用于沉淀和复用跨项目的 Agent 工作流规范。后续会随着实践不断新增更多 skill。

## 目录结构约定

每个 skill 独立存放在 `skills/<skill-name>/` 目录下，以 `SKILL.md` 作为入口文件：

```text
47powers/
├── LICENSE
├── README.md
├── README.cn.md
└── skills/
    └── <skill-name>/
        ├── SKILL.md           # 必需：YAML frontmatter 元数据与 skill 指导正文
        ├── agents/            # 可选：特定 Agent 平台的展示或配置元数据（如 openai.yaml）
        ├── references/        # 可选：字段定义、示例与参考文档
        └── scripts/           # 可选：辅助脚本或配套资源
```

## 当前已收录的 Skills

| Skill 名称 | 路径 | 触发方式 | 简要说明 |
| --- | --- | --- | --- |
| `cross-verify` | [`skills/cross-verify/SKILL.md`](skills/cross-verify/SKILL.md) | 仅显式调用 | 调度全新隔离的独立 Agent（优先跨模型提供商）按结构化验收标准对已完成任务做无偏验收。配套包含 [`references/delegation-template.md`](skills/cross-verify/references/delegation-template.md) 与 [`references/verification-report-format.md`](skills/cross-verify/references/verification-report-format.md)。 |
| `interrogate` | [`skills/interrogate/SKILL.md`](skills/interrogate/SKILL.md) | 仅显式调用 | 对抗式多 Agent 评审，主动尝试击破改动或设计，仅保留经实际运行验证成立的问题。 |
| `principle-prove-it-works` | [`skills/principle-prove-it-works/SKILL.md`](skills/principle-prove-it-works/SKILL.md) | 仅显式调用 | 声明完成前直接针对真实产物做实测验证（运行功能、读取真实值、核对 diff），不依赖自述或代理指标。 |
| `product-intel` | [`skills/product-intel/SKILL.md`](skills/product-intel/SKILL.md) | 自动 / 显式 | 跨品类商品数据采集、补全与核验：支持按品牌/型号/品类建立商品库，从官方站点、手册、评测或图片提取技术参数，梳理装备兼容性与价格证据，并输出可追溯的 Excel 或 JSON 数据集。配套包含 [`references/records.md`](skills/product-intel/references/records.md) 与 [`agents/openai.yaml`](skills/product-intel/agents/openai.yaml)。 |
| `show-me-your-work` | [`skills/show-me-your-work/SKILL.md`](skills/show-me-your-work/SKILL.md) | 仅显式调用 | 为长周期或无人值守任务维护可审计的只追加 TSV 决策日志（`decisions.tsv`）与记录校验。配套包含 [`references/decision-log-template.tsv`](skills/show-me-your-work/references/decision-log-template.tsv) 与 [`scripts/log.sh`](skills/show-me-your-work/scripts/log.sh)。 |
| `swarm` | [`skills/swarm/SKILL.md`](skills/swarm/SKILL.md) | 仅显式调用 | 并行扇出多个 worker 执行覆盖、竞速或探索任务，等待全部完成后汇总为单份报告。 |
| `upstream-craft` | [`skills/upstream-craft/SKILL.md`](skills/upstream-craft/SKILL.md) | 自动 / 显式 | 从本地异常和 GitHub Issue 中筛选贡献机会，复现问题、分析根因、制定修复计划并完成本地测试，准备 PR 并跟进评审。附 [Orca 贡献经验](skills/upstream-craft/references/orca.md)。 |

## 使用方式

1. 将仓库克隆到本地：

   ```bash
   git clone https://github.com/Zzzx4Young/47powers.git
   ```

2. 将所需 skill 目录复制或软链接到对应 Agent 的 skills 目录（支持项目级或用户级）：

   **复制到项目级或用户级 skills 目录：**

   ```bash
   # 项目级共享 skills 目录
   mkdir -p /path/to/your-project/.agents/skills
   cp -r /path/to/47powers/skills/product-intel /path/to/your-project/.agents/skills/

   # 或用户级 skills 目录（按所用 Agent 路径调整）
   mkdir -p ~/.agents/skills
   cp -r /path/to/47powers/skills/product-intel ~/.agents/skills/
   ```

   **或创建软链接以便跟随仓库更新：**

   ```bash
   ln -s /path/to/47powers/skills/product-intel ~/.agents/skills/product-intel
   ```

   常见的 Agent skills 目录包括 `<project>/.agents/skills/`、`~/.agents/skills/`、`~/.codex/skills/`、`~/.claude/skills/`、`~/.gemini/config/skills/` 等，请以实际使用的 Agent 配置为准。

## 新增 Skill 规范

后续向本仓库补充新 skill 时，请遵循以下约定：

1. **命名与目录**：在 `skills/<skill-name>/` 下新建目录，目录名使用小写 kebab-case，并与 `SKILL.md` 中的 `name` 字段保持一致。
2. **入口文件**：必须包含 `skills/<skill-name>/SKILL.md`，顶部提供规范的 YAML frontmatter（包含 `name` 与清晰的触发场景 `description`），正文编写明确可执行的步骤。
3. **自包含原则**：所有关联文档、模板或脚本统一放在该 skill 目录内（如 `references/`、`agents/`、`scripts/`），使用相对路径引用，不硬编码外部项目路径。
4. **同步文档**：新增或调整 skill 后，同步更新 [README.md](README.md) 与 [README.cn.md](README.cn.md) 中的 Skills 列表。

## License

本仓库采用 [Apache License 2.0](LICENSE) 开源许可证。
