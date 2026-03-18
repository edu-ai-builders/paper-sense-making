# Pipeline Interface Spec
**与上下游 skill 的接口规范**

---

## 上游接口

### 来自 skill-paper-discovery

```
/sensemaking
profile: [用户 profile 自然语言]
recommendation_reason: [为什么推荐这篇，可选]

[论文全文]
```

`recommendation_reason` 可选。有了它，sensemaking 生成认知冲突时可以参考"为什么选中这篇"。

### 来自 skill-user-profile

如果上游有结构化 profile，转换为自然语言传入即可。
**不要**直接传 JSON 结构——sensemaking 需要从自然语言里推断隐含假设，结构化字段只暴露显式知识。

---

## 下游接口

### 输出给 skill-visual-knowledge-design

```json
{
  "learning_loop": "...",
  "system_pipeline": "...",
  "pedagogy": { "name": "...", "note": "..." }
}
```

触发：完成 sensemaking 后发 `/可视化`

### 输出给 skill-paper-to-prd

```json
{
  "productization": { "feature_seed": "...", "interaction_pattern": "...", "teachable_logic": "..." },
  "decisions": [...],
  "profile_read": "..."
}
```

触发：完成 sensemaking 后发 `/prd`

---

## 完整 JSON Schema

```typescript
interface SensemakingOutput {
  profile_read: string
  paper_title: string
  paper_type: 'Learning Science' | 'AI System' | 'EdTech Design' | 'Empirical Study' | 'Theory' | 'Mixed'
  paper_type_reason: string
  relevance: {
    score: 'High' | 'Medium' | 'Low'
    reason: string
  }
  claims: Array<{
    text: string
    is_central: boolean
  }>
  learning_loop: Array<{
    step: number
    actor: string
    action: string
  }>
  pedagogy: {
    name: string
    explicit: boolean
    note: string
  }
  system_pipeline: string          // 箭头连接，一行
  human_roles: {
    ai: string
    teacher: string
    student: string
  }
  conflicts: Array<{
    schema: string                 // 用户隐含假设
    finding: string                // paper 的挑战性发现（内容本身）
    implication: string            // 对用户项目的含义
  }>
  no_conflict_note: string         // 没有冲突时说明，否则空字符串
  productization: {
    feature_seed: string
    interaction_pattern: string
    teachable_logic: string
  }
  decisions: Array<{
    type: 'do' | 'pause' | 'rethink'
    text: string
  }>
  open_questions: string[]
  takeaway: string                 // 第一人称，一句话
}
```
