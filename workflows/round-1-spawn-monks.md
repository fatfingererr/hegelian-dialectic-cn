# Round 1: Generate Prompts + Spawn Monks

<objective>
生成两个 Monk prompts，使用 sessions_spawn 开独立 session 执行，产出全力相信的立场论述。
</objective>

<required_reading>
- templates/monk_prompt.md（Prompt 结构）
- references/belief-burden-catalog.md（校准参考）
</required_reading>

<process>
## Step 1: 读取 context_briefing.md

```bash
cat ~/.openclaw/dialectics/<topic>/context_briefing.md
```

确认：
- Monk A 要相信什么
- Monk B 要相信什么
- 需要避免的 degenerate framing

## Step 2: 生成 Monk Prompts

使用 templates/monk_prompt.md 结构，为每个 Monk 生成 prompt：

**必须包含的元素：**

1. **ROLE**: "你是 Electric Monk，你的工作是*相信*[立场]，以全力信念代表一个需要从外部分析它的人类..."

2. **FRAMING CORRECTIONS**: 预防 degenerate framing
   - "重要：你的论证不是[明显弱版本]..."

3. **CONTEXT BRIEFING**: 指向 context_briefing.md
   - "阅读这份背景..."

4. **ARGUMENT STRUCTURE**:
   - 本体论主张：这个东西*是*什么？
   - 对手最强案例（用他们认可的术语陈述）
   - 诊断对方的失败
   - 更深的原则
   - 推到极端
   - 展示推理骨架

5. **ANTI-HEDGING**: "你是 Electric Monk。你的唯一工作是完全相信这个立场..."

6. **LENGTH**: Round 1: 1500-2000 字

## Step 3: Spawn Monks

使用 sessions_spawn 开两个独立 session：

**Monk A:**
```
sessions_spawn(
  task="[Monk A Prompt 完整内容]",
  label="monk-a-<topic>",
  model="opus"  // 或根据需要调整
)
```

**Monk B:**
```
sessions_spawn(
  task="[Monk B Prompt 完整内容]",
  label="monk-b-<topic>",
  model="opus"
)
```

**等待两者完成。**

## Step 4: 收集输出

从 spawn 结果中提取输出，保存到：
- `dialectics/<topic>/monk_a_output.md`
- `dialectics/<topic>/monk_b_output.md`

## Step 5: 品质检查

检查每个输出：

| 检查项                  | 通过条件                           |
|-------------------------|------------------------------------|
| 全力相信                | 没有 hedge、没有"两边都有道理"     |
| 避开 degenerate framing | 没有落入明显/无聊的版本            |
| 基于证据                | 引用具体证据，不是泛泛而谈         |
| 结构完整                | 包含本体论主张、对手案例、失败诊断 |

**如果 Monk 输出 hedge 或偏离：** 不要 nudge，直接用修正后的 prompt 重新 spawn。

## Step 6: Decorrelation Check

验证两个 Monk 真的分歧了：

- 他们引用的证据是否*不同*？
- 他们使用的概念词汇是否*不同*？
- 他们的隐含假设是否*分歧*？

如果 decorrelation 低（同框架不同结论），考虑重新制定信仰负担。

## Step 7: 呈现给用户

向用户展示两个输出，并说明：

> 这是两篇论述 -- 各自完全承诺张力的一边。
>
> **重要事项：**
> - 这些会出错。纠正任何偏离的地方。
> - 第一轮是最不深刻的。真正的洞察在第 2-3 轮。
> - 加入任何想到的东西。
>
> **问题：**
> 1. 这些准确捕捉了立场吗？
> 2. 有没有任一 Monk 的主张应该用他们没考虑的证据来测试？

如果用户识别出可测试的主张，执行额外研究。
</process>

<output>
完成时产出：
- `dialectics/<topic>/monk_a_output.md`
- `dialectics/<topic>/monk_b_output.md`

然后告知用户：
> Round 1 完成。两个 Monk 输出已保存。
> 准备好进入 Round 2（Determinate Negation 结构分析）了吗？
</output>

<success_criteria>
- [ ] 两个 Monk prompts 包含所有必要元素
- [ ] 使用 sessions_spawn 独立执行
- [ ] 输出没有 hedge
- [ ] Decorrelation 通过（真的用不同框架思考）
- [ ] 用户确认准确性
</success_criteria>
</output>
