# Round 3: Sublation（Aufhebung 综合）

<objective>
生成真正的综合 -- 同时取消、保留、提升两个立场，产出转化问题本身的新概念。
</objective>

<required_reading>
- references/sublation-checklist.md（什么是/不是 Aufhebung）
- references/theoretical-foundations.md（Hegel 综合概念）
</required_reading>

<process>
## Step 1: 读取分析

```bash
cat ~/.openclaw/dialectics/<topic>/determinate_negation.md
```

特别注意：
- 综合标准（必须完成什么）
- Boydian decomposition 的跨领域材料
- 隐藏问题

## Step 2: 综合的三重动作

综合必须同时做到：

| 动作         | 说明                           | 检查                   |
|--------------|--------------------------------|------------------------|
| **CANCEL**   | 两个原始立场作为完整真理被取消 | 不是"A 对"也不是"B 对" |
| **PRESERVE** | 保留每个立场的 genuine insight | 两边的核心洞察都还在   |
| **ELEVATE**  | 提升到转化问题本身的新概念     | 问题被重新定义了       |

## Step 3: Sublation 不是什么

**这些都不是真正的 Sublation：**

| 错误类型 | 示例                         | 为什么是错的     |
|----------|------------------------------|------------------|
| 分工     | "某些情况用 A，某些情况用 B" | 没有创造新概念   |
| 妥协     | "结合 A 和 B 的优点"         | 在同一领域内重组 |
| 投降     | "看情况"                     | 放弃思考         |
| 政策建议 | "A 应该更开放"               | 不是概念重构     |
| 平衡观   | "两边都有道理"               | 思考缺席         |

## Step 4: Sublation 是什么

**真正的 Sublation：**

- 对这个东西*是什么*的概念重构 -- 可能改变分析单位本身
- 具体到可以行动或架构性地 sketch
- Monk A 和 Monk B 都无法从他们的框架内提出或想象
- 一旦陈述，就很难回到旧的思考方式
- **有封闭属性**：综合本身可以作为下一轮的输入

## Step 5: Abduction Test

综合是 abductive hypothesis，不是逻辑结论。

问自己：

> 如果有人先听到这个综合，他们会预测两个 Monk 立场的大致形状吗？

- **是** --> 你找到了真正的重新框架
- **否** --> 你可能只是妥协了

## Step 6: 评估 Abduction 类型

| 类型                                   | 说明                            | 品质                         |
|----------------------------------------|---------------------------------|------------------------------|
| (a) Selective                          | 从现有框架中选择                | 最弱 -- 本质上是中间派       |
| (b) Conditional-creative               | 创造已知概念间的新关系          | 中等 -- 大多数好综合达到这里 |
| (c) Propositional-conditional-creative | 引入 genuinely 新概念或结构原则 | 最强 -- 最好的递归轮产出这个 |

目标 (c)，接受 (b) 如果它真的解决了矛盾。如果停在 (a)，push harder。

## Step 7: 验证测试（草稿）

在发送给 Monks 前，草拟你*期望*的验证回应：

**Monk A 应该说：**
> "是的，这保留了我关于 [X] 的核心洞察，但我现在看到我对 [Y] 是错的，因为我困在 [Z 假设] 里"

**Monk B 应该说：**
> "是的，这保留了我关于 [X] 的核心洞察，但我现在看到我对 [Y] 是错的，因为我困在 [Z 假设] 里"

**如果你无法草拟这些的说服力版本，你的 sublation 可能不够好。** 在进入 Round 4 前修订。

## Step 8: 新矛盾

识别这个 sublation 生成的新矛盾：

> 这个综合本身产生的新张力是 [?]

一个 genuine sublation 是 fertile 的，不是 final 的。如果没有新张力，可能只是伪装的妥协。

## Step 9: 框架为模型更新

以明确的模型更新结束：

> 在这个 dialectic 之前，假设是 [X]。
> A 和 B 之间的矛盾揭示了 [Y]。
> 更新后的模型是 [Z]，因为...

## Step 10: 呈现给用户

在发送给 Monks 验证前，先呈现给用户：

> 这是我的综合。记住 -- 这是你的判断最有价值的地方。
> 这感觉真实吗？有遗漏吗？有哪部分像是打马虎眼或妥协而不是 genuine insight？
> Push back 任何不对劲的地方。我宁可现在修订也不要验证有问题的东西。

如果用户识别问题，修订后再进入 Round 4。

## Step 11: 写入 sublation.md

保存完整综合到：

```
~/.openclaw/dialectics/<topic>/sublation.md
```

包含：
- 综合陈述
- 三重动作检查（Cancel/Preserve/Elevate）
- Abduction test 结果
- Abduction 类型评估
- 预期验证回应草稿
- 新矛盾识别
- 模型更新
</process>

<output>
完成时产出：
- `dialectics/<topic>/sublation.md`

然后告知用户：
> Round 3 完成。Sublation 已保存。
> 准备好进入 Round 4（让 Monks 验证）了吗？
</output>

<success_criteria>
- [ ] 综合通过三重动作检查
- [ ] 不是分工/妥协/投降/政策建议
- [ ] 通过 Abduction test
- [ ] 能草拟说服力的验证回应
- [ ] 识别了新矛盾
- [ ] 用户确认综合
</success_criteria>
</output>
