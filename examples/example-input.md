# 示例输入
**Example Input · skill-paper-sensemaking**

---

## 基本格式

```
/sensemaking
profile: [用户的自然语言描述，不需要结构化，一句话到几句话都可以]

[论文全文直接粘贴]
```

---

## 示例 A：EdTech 创业者（本 repo 的真实运行案例）

```
/sensemaking
profile: EdTech创业者兼教育学博士，构建edu-ai-builders skill pipeline，
熟悉scaffolding/ZPD等学习科学框架，正在做AI教育内容创作，
对vibe coding话题本身有直接的创作和产品兴趣

[粘贴论文全文]
```

**对应输出：** 见 `example-output.json`（真实运行结果）

---

## 示例 B：数学老师

```
/sensemaking
profile: 初中数学老师，正在设计一个让学生练习几何证明的工具。
学生总是抄答案或完全放弃，我想用 AI 在思考过程中给提示，
而不是直接给答案。了解 scaffolding 概念，不清楚怎么用 AI 实现。

[论文全文]
```

**Claude 会推断的 existing schema：**
- 提示 = 给一个 hint 让学生往下做
- AI 的角色 = 更聪明的答案提供者
- 只要不直接给答案就是好的 scaffold

---

## 示例 C：教育学博士生

```
/sensemaking
profile: 教育学 PhD，研究方向是 formative assessment 在 AI 时代的变化。
读这篇 paper 是为了找 literature gap，看现有研究在 AI feedback 的
学习机制上还没研究清楚什么。对这个领域比较熟悉。

[论文全文]
```

**Claude 会推断的 existing schema：**
- 已有扎实理论基础，认知冲突不太会发生在教学法层面
- 更可能在研究方法或结论局限性上产生冲突

---

## 来自上游 skill 的格式

如果由 `skill-paper-discovery` 传入，可以附带推荐理由：

```
/sensemaking
profile: [用户 profile]
recommendation_reason: [discovery skill 为什么推荐这篇，可选]

[论文全文]
```

---

## 最短触发

一句话 profile 也完全可以，Claude 会自己推断更多 schema：

```
/sensemaking
profile: 数学老师，想做 proof 反馈工具，熟悉 scaffolding

[论文全文]
```
