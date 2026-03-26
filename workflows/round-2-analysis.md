# Round 2: Determinate Negation（结构分析）

<objective>
分析两个 Monk 输出的矛盾结构，找出自我瓦解点、共享假设、特定失败模式，并执行 Boydian decomposition。
</objective>

<required_reading>
- references/theoretical-foundations.md（Hegel + Boyd 框架）
</required_reading>

<process>
## Step 0: 写下初始猜测

**在开始正式分析前，用一句话写下你目前对综合的最佳猜测。**

把它放一边。Phase 3 结束时比较。如果最终综合与初始猜测实质相似，你可能是在 pattern-matching 而不是真正综合。

## Step 1: 读取 Monk 输出

```bash
cat ~/.openclaw/dialectics/<topic>/monk_a_output.md
cat ~/.openclaw/dialectics/<topic>/monk_b_output.md
```

**重要：把 Monk 输出当作证词，不是证据。** Monks 会过度陈述、confabulate。提取*结构*，不要被修辞说服。

## Step 2: 自我瓦解分析（Self-Sublation）

**在比较之前，先分析每篇论述的内部矛盾。**

对每个 Monk 问：

> 这个立场推到逻辑极端时，在哪里破坏了自己的前提？

| Monk | 内部张力            | 指向什么         |
|------|---------------------|------------------|
| A    | [立场 A 的自我矛盾] | [它试图成为什么] |
| B    | [立场 B 的自我矛盾] | [它试图成为什么] |

**最深的综合材料往往来自各立场与自己的分歧，而非与对方的分歧。**

## Step 3: 表面矛盾

用最简单形式陈述表面分歧：

> Monk A 认为这是关于 [X]
> Monk B 认为这是关于 [Y]
> 表面上，他们在争论 [Z]

## Step 4: 共享假设

找出双方隐含同意但没意识到的：

| 类型     | 共享假设                   |
|----------|----------------------------|
| 分析单位 | 两者都假设 [?]             |
| 核心问题 | 两者都认为 [?] 是中心问题  |
| 领域模型 | 两者都假设 [?] 如何运作    |
| 框架约束 | 什么框架限制了两者的视野？ |

**共享假设往往是真正限制所在。**

## Step 5: Determinate Negation

对每个 Monk，识别*特定*失败方式：

**不是:**
- "Monk A 错了"（抽象否定 -- 无用）
- "两者都有道理"（妥协 -- 无用）

**而是:**
- "Monk A 失败因为 [特定失败]，这揭示了 [特定缺失]"
- "Monk B 失败因为 [特定失败]，这揭示了 [特定缺失]"

**失败是互补的** -- 每个盲点是另一个能部分看到的东西。

## Step 6: 隐藏问题

表达矛盾*真正*关于的更深问题 -- 两个 Monk 都没问的问题，因为他们太执着于自己的答案：

> 这个矛盾真正在问的是: [?]

这应该重新框架整个辩论。

## Step 7: Boydian Decomposition（打碎阶段）

**关键步骤：打碎两个立场为原子部分。**

1. **识别通用空间** -- 两个立场共享的抽象关系结构
   - 共同的分析单位
   - 共同的因果模型
   - 共同的时间框架

2. **列出原子组件** -- 剥离来源的个别主张、机制、证据、假设、隐喻、原则
   - 不要按立场组织
   - 创建无结构集合

3. **寻找惊人连结** -- 来自不同立场的部分之间的意外连结
   - A 的机制如何照亮 B 的证据？
   - B 的假设如何重新框架 A 的原则？

4. **跨领域材料** -- 原始辩论空间*之外*的类比、框架、机制
   - 什么邻近领域可能绑定这些部分？

**新兴结构测试：** 综合必须有*两个输入都没有*的组织属性。如果每个元素都可追溯到某个 Monk，你只是重组，没有创造。

## Step 8: 综合标准

在尝试综合前，指定它必须完成什么：

- 必须保留 [A 的特定洞察]
- 必须保留 [B 的特定洞察]
- 必须溶解 [两者陷入的共享假设]
- 必须回答 [隐藏问题]

## Step 9: 写入 determinate_negation.md

保存所有分析到：

```
~/.openclaw/dialectics/<topic>/determinate_negation.md
```

包含：
- 初始猜测（Step 0）
- 自我瓦解分析
- 表面矛盾
- 共享假设
- Determinate negation（特定失败）
- 隐藏问题
- Boydian decomposition 结果
- 综合标准
</process>

<output>
完成时产出：
- `dialectics/<topic>/determinate_negation.md`

然后告知用户：
> Round 2 完成。结构分析已保存。
> 准备好进入 Round 3（Sublation 综合）了吗？
</output>

<success_criteria>
- [ ] 两个 Monk 都有自我瓦解分析
- [ ] 共享假设已识别
- [ ] Determinate negation 是特定的，不是抽象的
- [ ] 隐藏问题重新框架了辩论
- [ ] Boydian decomposition 找到跨领域连结
- [ ] 综合标准明确
</success_criteria>
</output>
