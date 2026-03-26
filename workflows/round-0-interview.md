# Round 0: Elenctic Interview

<objective>
通过苏格拉底式访谈，挖掘用户真正在挣扎的矛盾，并产出 context_briefing.md
</objective>

<required_reading>
- references/belief-burden-catalog.md（识别用户的信仰负担类型）
</required_reading>

<process>
## Step 1: 解释流程

向用户说明即将发生什么：

> 这个流程是这样的：
>
> **Step 1: 访谈** -- 我会问你一堆问题。不是考试，是为了理解你真正在挣扎什么。
>
> **Step 2: 两个 Electric Monks** -- 我会创建两个 AI 代理，各自*完全相信*你面临的张力的一边。他们不会 hedge 或试图平衡。
>
> **Step 3: 结构分析与综合** -- 我会分析每个立场*如何*失败，找到底层更深的问题，建立一个转化问题本身的综合。
>
> **Step 4: 继续深挖** -- 每次综合都会产生新张力。我们会做多轮，每轮都更锐利。第一轮是校准，真正的突破通常在第 2-3 轮。
>
> **最重要的：你是最佳洞察的来源。** 随时打断我。纠正错误假设。丢出新想法。

## Step 2: 确定模式

询问用户的情况，判断：

- **Mode A (Stress-Test)**: 用户有一个想法想挑战 --> 你需要找出最强的反论
- **Mode B (Opposition)**: 用户有两个立场在张力中 --> 你需要精炼两者到 steelman 形式

## Step 3: Elenctic Probing（核心访谈）

使用这些问题探测：

| 探测目标     | 问题                                     |
|--------------|------------------------------------------|
| 隐藏假设     | "你最强的直觉是什么？它在哪里崩溃？"     |
| 改变条件     | "什么会改变你的想法？"                   |
| 真实目标     | "你实际上在优化什么？"                   |
| 最担心的反论 | "对方观点中最让你担心的版本是什么？"     |
| 决策 vs 理解 | "这是你需要做的决策，还是想建立的理解？" |

**花 6-10 个来回在这步骤。**

## Step 4: 识别信仰负担

根据访谈，判断用户属于哪种认知模式（参考 belief-burden-catalog.md）：

| 模式                 | 信号                           | Monk 校准                                            |
|----------------------|--------------------------------|------------------------------------------------------|
| Convergent Visionary | 有强论点，想"压力测试"         | Monk A 验证核心洞察，Monk B 相信不同愿景             |
| Empathic Integrator  | 描述多个竞争需求，难以取舍     | Monk A 验证愿景，Monk B 相信具体现实约束             |
| Exploratory Debater  | 可以流利地表达两边，但无法决定 | Monk A 相信行为历史，Monk B 相信陈述价值             |
| Practical Executor   | 引用数据、过去结果             | Monk A 验证系统，Monk B 质疑目标                     |
| Possibility Explorer | 描述多个热情/承诺              | Monk A/B 各取用户自己的承诺推到极端                  |
| Steady Guardian      | 以既定流程描述情况             | Monk A 说明现有方法的智慧，Monk B 研究完全不同的解法 |

**不要宣布你的判断。只是用它来校准 Monk prompts。**

## Step 5: 写入 context_briefing.md

建立文件夹并写入：

```bash
mkdir -p ~/.openclaw/dialectics/<topic>
```

使用 templates/context_briefing.md 格式，包含：

- 张力摘要
- 用户的承诺/价值观
- 约束条件（哪些是真实的，哪些是假设的）
- 利害关系人及其能力
- 你识别的最深矛盾
- 两个 Monk 各自要相信的立场

## Step 6: 确认框架

向用户确认：

> 这是我理解的两个立场...
> 这是我认为的真正张力...
> 这是我会让每个代理研究和论证的...
> **我们有遗漏的公司、思想家、比较类别或证据吗？**

如果用户识别出缺口，补充研究后更新 briefing。
</process>

<output>
完成时产出：
- `dialectics/<topic>/context_briefing.md`

然后告知用户：
> Round 0 完成。context_briefing.md 已保存。
> 准备好进入 Round 1（生成 Monk prompts + spawn）了吗？
</output>

<success_criteria>
- [ ] 进行了 6-10 个来回的访谈
- [ ] 识别了用户的信仰负担类型
- [ ] context_briefing.md 包含所有必要区块
- [ ] 用户确认框架正确
</success_criteria>
</output>
