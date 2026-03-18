# Design Decisions
**skill-paper-sensemaking 的设计决策记录**

---

## 决策 1：一次性输出，不做多轮对话引导

**背景：** v0.1 是对话式的，先问用户是谁，再用苏格拉底式提问逐步引导。

**问题：** 这个 skill 是 pipeline 的一个节点，不是独立产品。用户 profile 和 paper 都已经确定，再问是重复劳动，也打断了 pipeline 的流畅性。

**决策：** profile + paper 进来，所有结果一次性出去。用户如果想深入，用后续指令（`/深挖`、`/产品`）触发。

---

## 决策 2：Profile 用自然语言，不用结构化字段

**背景：** 考虑过用固定字段（角色、领域、当前项目、熟悉的教学法）来结构化 profile。

**问题：** 固定字段会把用户框死，更重要的是：结构化 profile 只暴露用户说自己知道什么，而 sensemaking 需要的是推断用户**没有意识到自己相信**的假设（existing schema）。这两者是不同的。

**决策：** Profile 用自然语言。Claude 从中推断 existing schema，用这个隐含假设来生成认知冲突。

---

## 决策 3：认知冲突必须基于推断的 schema，不能强行制造

**背景：** 某篇 paper 对某个用户可能完全没有新东西。

**问题：** 强行生成冲突会让输出失去信任度。

**决策：** 如果真的没有冲突，在 `no_conflict_note` 里诚实说明。这本身也是有价值的信息——说明用户的认知已经很准确，或者这篇 paper 对他们来说太简单了。

---

## 决策 4：Canvas 是纯展示层，不做交互问答

**背景：** 早期版本的 canvas 有 highlight 交互、对话触发、实时问答。

**问题：** Canvas 承担了太多职责。交互问答应该发生在 terminal / 聊天窗口，canvas 只负责展示结构化结果。

**决策：** Canvas = JSON 渲染器 + 用户写读后重构的空间。所有对话在聊天窗口进行。

---

## 决策 5：信息茧房问题不在本 skill 里解决

**背景：** 如果 profile 是静态的，discovery skill 推荐的 paper 会越来越符合用户已有认知，sensemaking 的 cognitive conflict 会越来越少。

**决策：** 这个问题属于 `skill-paper-discovery` 的职责范围。Discovery skill 需要在推荐时平衡"用户感兴趣的"和"用户还不知道的"。Sensemaking skill 只负责分析已经选定的 paper，不参与推荐逻辑。

---

## 版本历史

| 版本 | 核心变化 |
|------|---------|
| v0.1 | 对话式，先问用户问题，苏格拉底式引导，Phase 1 + Phase 2 两阶段 |
| v0.2 | Pipeline 节点，一次性输入输出，不问问题，profile 用自然语言 |

---

## 待解决

- [ ] 多篇 paper 对比 sensemaking（`/对比` 指令的完整实现）
- [ ] Profile 随 sensemaking 次数积累的演化机制
- [ ] 与 `skill-paper-discovery` 的 anti-echo-chamber 对接
- [ ] Bootstrapping problem：用户没有领域知识时如何验证 LLM 给出的分析是否准确
