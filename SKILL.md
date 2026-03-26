---
name: hegelian-dialectic
description: Electric Monks 辩证引擎。两个子代理（Monks）全力相信对立立场，第三个（orchestrator）做结构分析与综合。适用于价值冲突、架构选择、策略纠结、想逼出更深层思考的问题。
metadata:
  openclaw:
    emoji: "⚡"
    based_on: "https://github.com/KyleAMathews/hegelian-dialectic-skill"
---

<essential_principles>
## 核心概念（开始前必读）

**Rao: 这是人工信仰系统，不是 AI**
- Monks 不是为你思考，是为你"相信"
- 人类推理的瓶颈是信仰惯性：一旦持有立场，就无法同时以全力相信其否定
- Monks 消除这个成本，让你成为纯粹的结构分析者

**Hegel: 矛盾如何解决**
- 引擎是"determinate negation"-- 不是"这是错的"而是"这以特定方式错误，指向缺失的东西"
- 综合（Aufhebung）同时取消、保留、提升 -- 不是妥协
- 如果你的综合可以由任一 Monk 在和解心态下提出，那就不是真正的 Aufhebung

**Boyd: 创造力如何运作**
- 不能在同一领域内重组来综合新事物
- 必须先打碎现有概念（destruction），再找跨领域连结（creation）
- 这就是 Boydian decomposition 步骤存在的原因

## 何时使用

适用：
- 想压力测试一个想法
- 在两个立场间撕裂，张力是真实的
- 决策有真实风险，权衡不清
- 想建立更深的心智模型
- 需求真的冲突，不能用简单权衡解决

不适用：
- 问题是纯经验性的（查资料就好）
- 一方明显正确
- 想要快速建议，不是深度分析

## 文件夹结构

**Skill 本体**
```
skills/hegelian-dialectic/
├── SKILL.md
├── workflows/
├── templates/
├── references/
```

**每个 Dialectic Topic**
```
dialectics/<topic>/
├── context_briefing.md      # Round 0 产出
├── monk_a_output.md         # Round 1 产出
├── monk_b_output.md         # Round 1 产出
├── determinate_negation.md  # Round 2 产出
├── sublation.md             # Round 3 产出
├── dialectic_queue.md       # Round 5 产出（下一轮方向）
└── round_notes.md           # 你的修正/观察
```

## 执行方式

使用 `sessions_spawn` 开独立 session 模拟 Monk A/B（符合原作者"独立 context"要求）

## 模型建议

- **Orchestrator / Synthesis**: opus（重型推理）
- **Monk A/B**: 可用稍弱模型但品质会掉
</essential_principles>

<intake>
你想做什么？

1. **开始新 Dialectic** -- 建立 topic 文件夹，进入 Round 0 访谈
2. **继续现有 Dialectic** -- 从上次中断处继续
3. **查看 Dialectic Queue** -- 看有哪些待探索方向
4. **阅读理论基础** -- 了解 Rao/Hegel/Boyd 框架

**示例输入：**
- "1, topic=是否该换工作"
- "1, topic=微服务 vs 单体架构"
- "2, topic=career-decision"
- "3"
</intake>

<routing>
| 回应 | 下一步 | Workflow |
|------|--------|----------|
| 1, "新", "开始", "start" | 询问 topic | workflows/round-0-interview.md |
| 2, "继续", "continue" | 询问 topic 名称 | 检查进度后路由到对应 round |
| 3, "queue", "待探索" | 列出所有 dialectic_queue.md | 直接读取 |
| 4, "理论", "theory" | 阅读基础 | references/theoretical-foundations.md |

**Round 路由（继续时用）：**
- 有 context_briefing.md 但没有 monk 输出 --> workflows/round-1-spawn-monks.md
- 有 monk 输出但没有 determinate_negation.md --> workflows/round-2-analysis.md
- 有 determinate_negation.md 但没有 sublation.md --> workflows/round-3-synthesis.md
- 有 sublation.md 但没有验证 --> workflows/round-4-validation.md
- 有完整一轮 --> workflows/round-5-recursion.md
</routing>

<quick_reference>
## 快速流程

```
Round 0: Elenctic Interview --> context_briefing.md
         |
Round 1: Spawn Monks --> monk_a_output.md, monk_b_output.md
         |
Round 2: Determinate Negation --> determinate_negation.md
         |
Round 3: Sublation (Aufhebung) --> sublation.md
         |
Round 4: Validation (Monks 评估)
         |
Round 5: Recursion --> dialectic_queue.md --> 选择后回到 Round 1
```

## 关键命令

```bash
# 建立新 topic
mkdir -p ~/.openclaw/dialectics/my-topic

# Spawn Monk（示例）
sessions_spawn(task="你是 Monk A...", label="monk-a-<topic>")

# 查看进度
ls ~/.openclaw/dialectics/<topic>/
```
</quick_reference>

<reference_index>
## 参考文件

**references/**
- `theoretical-foundations.md` -- Rao/Hegel/Boyd 三大框架
- `belief-burden-catalog.md` -- 六种认知风格与 Monk 校准
- `sublation-checklist.md` -- 什么是/不是真正的 Aufhebung

**templates/**
- `context_briefing.md` -- Round 0 输出模板
- `monk_prompt.md` -- Monk prompt 结构
- `synthesis_output.md` -- Sublation 输出模板
</reference_index>

<workflows_index>
## Workflows

| Workflow | 对应 Phase |
|----------|------------|
| round-0-interview.md | Phase 1: Elenctic Interview + Research |
| round-1-spawn-monks.md | Phase 2-3: Generate Prompts + Spawn |
| round-2-analysis.md | Phase 4: Determinate Negation |
| round-3-synthesis.md | Phase 5: Sublation / Aufhebung |
| round-4-validation.md | Phase 6: Validation |
| round-5-recursion.md | Phase 7: Recursion |
</workflows_index>

<success_criteria>
完成一个完整 Dialectic cycle 时：
- [ ] context_briefing.md 存在且用户确认
- [ ] 两个 Monk 输出都是全力相信，没有 hedge
- [ ] determinate_negation.md 包含自我瓦解分析
- [ ] sublation.md 通过 abduction test
- [ ] 至少一个 Monk 感觉被 elevated（不是 defeated）
- [ ] dialectic_queue.md 列出 2-4 个递归方向
- [ ] 用户选择了下一轮方向（或明确结束）
</success_criteria>
</output>
