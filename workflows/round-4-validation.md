# Round 4: Validation（Monks 验证）

<objective>
让原始 Monks 评估综合：他们是被 elevated（保留在更大真理中）还是 defeated（被驳回）？并用敌对审计员攻击综合。
</objective>

<process>
## Step 1: 准备验证 Prompt

为每个 Monk 准备验证 prompt，包含：

1. **你原始立场的摘要**（从 monk_X_output.md）
2. **Determinate negation 的关键动作**（从 determinate_negation.md）
3. **Sublation 陈述**（从 sublation.md）

## Step 2: Spawn 验证 Sessions

使用 sessions_spawn 让 Monks 评估：

**Monk A 验证：**
```
sessions_spawn(
  task="你是 Monk A。你之前完全相信 [立场 A]。

  [原始立场摘要]

  现在，orchestrator 产出了这个综合：

  [Sublation 陈述]

  评估：你是否感觉被 ELEVATED（你的核心洞察被保留在更大的真理中）还是 DEFEATED（你的立场被驳回）？

  回答结构：
  1. 我的核心洞察是否被保留？[是/否，具体说明]
  2. 我对什么是错的？[具体说明]
  3. 我困在什么假设里？[具体说明]
  4. 整体评估：[ELEVATED / DEFEATED / PARTIALLY ELEVATED]",
  label="monk-a-validation-<topic>"
)
```

**Monk B 验证：** 同样结构

## Step 3: 敌对审计员

Spawn 一个全新的 agent，没有立场，唯一工作是攻击综合：

```
sessions_spawn(
  task="你是敌对审计员。你没有立场。你的唯一工作是找出这个综合的缺陷。

  [完整 dialectic context：两个 Monk 原始输出 + Sublation]

  攻击向量：
  1. 隐藏假设 -- 综合自己做了什么未声明的假设？
  2. 伪装妥协 -- 这真的是超越还是只是装扮过的妥协？
  3. 结构缺陷 -- 论证的哪个部分最弱？
  4. 遗漏材料 -- 有什么证据或框架会破坏这个综合？

  不要客气。找出最强的反驳。",
  label="hostile-auditor-<topic>",
  model="opus"  // 用最强模型
)
```

## Step 4: 分析验证结果

| Monk A 评估 | Monk B 评估 | 综合品质 | 行动              |
|-------------|-------------|----------|-------------------|
| ELEVATED    | ELEVATED    | 优秀     | 进入 Round 5      |
| ELEVATED    | PARTIALLY   | 可接受   | 考虑微调          |
| PARTIALLY   | ELEVATED    | 可接受   | 考虑微调          |
| DEFEATED    | * 或 *      | DEFEATED | 回到 Round 3 重做 |

**关键洞察：** 被 defeated 的 Monk 代表信仰掉在地上而不是被提升到更大的真理。这意味着 sublation 失败了。

## Step 5: 处理审计员攻击

对审计员的每个攻击：

| 攻击类型   | 处理                        |
|------------|-----------------------------|
| 有效且严重 | 回到 Round 3 修订 sublation |
| 有效但次要 | 记录为已知限制              |
| 无效       | 记录为已考虑并排除          |

## Step 6: 修订（如需要）

如果需要修订：

1. 逐一向用户呈现改进建议
2. 让用户决定接受哪些
3. 更新 sublation.md
4. 重新验证（可选）

## Step 7: 更新 round_notes.md

记录验证结果：

```
~/.openclaw/dialectics/<topic>/round_notes.md
```

包含：
- Monk A 验证结果
- Monk B 验证结果
- 审计员攻击及处理
- 任何修订
</process>

<output>
完成时产出：
- 更新的 `sublation.md`（如有修订）
- `round_notes.md` 验证记录

然后告知用户：
> Round 4 完成。验证结果：
> - Monk A: [ELEVATED/DEFEATED/PARTIALLY]
> - Monk B: [ELEVATED/DEFEATED/PARTIALLY]
> - 审计员攻击: [数量] 个，[处理结果]
>
> 准备好进入 Round 5（递归方向）了吗？
</output>

<success_criteria>
- [ ] 两个 Monk 都进行了验证
- [ ] 敌对审计员执行了攻击
- [ ] 至少一个 Monk 感觉被 ELEVATED
- [ ] 审计员攻击已处理
- [ ] round_notes.md 已更新
</success_criteria>
</output>
