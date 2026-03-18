# skill-paper-sensemaking

**论文意义建构 · Paper Sensemaking Skill**

> 不是摘要，是认知重构。

---

## 这个 skill 做什么

大多数"AI 读论文"工具的流程是：

```
paper → summary
```

这个 skill 的流程是：

```
paper + 你是谁 → 认知冲突 → 决定 → 带走
```

核心差异：**sensemaking ≠ 理解，= 认知重构**

- 理解：我知道这篇 paper 在说什么
- Sensemaking：这篇 paper 改变了我怎么看一件事

---

## 在 Pipeline 里的位置

```
skill-user-profile ──→ skill-paper-discovery
                                ↓
                   skill-paper-sensemaking   ← 你在这里
                                ↓
              ┌─────────────────┴──────────────────┐
              ↓                                    ↓
skill-visual-knowledge-design          skill-paper-to-prd
```

**前提条件：**
- 用户 profile 已知（一段自然语言描述，不需要结构化）
- Paper 已选定（用户 paste 全文或上传）

**不做的事：**
- 不问用户是谁
- 不做多轮引导问答
- 不推荐 paper

**输出：**
- 一次性完整 JSON，被 canvas artifact 直接渲染

---

## 文件结构

```
skill-paper-sensemaking/
│
├── README.md                           ← 你在这里
│
├── prompt/
│   └── system-prompt.md               ← 放进 Claude / OpenClaw 的完整 system prompt
│
├── artifact/
│   └── sensemaking-canvas.html        ← 粘贴 JSON 即可渲染的 canvas 界面
│
├── assets/
│   ├── pedagogy-reference.md          ← 8 种教学法参考库
│   └── paper-archetypes.md            ← 5 种论文类型与 sensemaking 重点
│
├── examples/
│   ├── example-input.md               ← 触发示例（多种 profile 场景）
│   └── example-output.json            ← 完整示例输出（真实运行结果）
│
└── docs/
    ├── design-decisions.md            ← 设计决策记录（为什么这样设计）
    └── pipeline-interface.md          ← 上下游接口规范 + JSON schema
```

---

## 快速开始

### Step 1：配置 system prompt

将 `prompt/system-prompt.md` 的内容加入：
- OpenClaw skill 配置
- Claude Project system prompt
- 任何支持 system prompt 的 AI 环境

### Step 2：触发

```
/sensemaking
profile: 我是初中数学老师，正在设计几何 proof 的反馈工具，熟悉 scaffolding，不熟悉 LLM

[粘贴论文全文]
```

一句话 profile 也可以：

```
/sensemaking
profile: EdTech 创业者，做 AI 教育内容，熟悉 learning sciences

[论文全文]
```

### Step 3：渲染

Claude 返回完整 JSON → 打开 `artifact/sensemaking-canvas.html` → 粘贴 JSON → 点"渲染 Canvas"

---

## 后续指令

输出完成后，可以继续：

| 指令 | 作用 |
|------|------|
| `/深挖 [冲突点]` | 苏格拉底式深入某个认知冲突 |
| `/产品` | 把 productization 展开成完整 feature spec |
| `/可视化` | 提取适合 slides 的内容（learning loop / pipeline） |
| `/prd` | 把 feature seed 展开成 PRD 草稿 |
| `/对比 [另一篇]` | 对比两篇 paper 的 sensemaking 结果 |

---

## L 等级

**L2** — 多步骤 workflow，人在循环中

输入 → AI 一次性分析 → 人在 canvas 查看 + 写读后重构 → 可选继续深入

---

## 相关 Skill

| Skill | 关系 |
|-------|------|
| `skill-paper-discovery` | 上游：找到并推荐这篇 paper |
| `skill-user-profile` | 上游：建立用户 profile |
| `skill-visual-knowledge-design` | 下游：learning loop → slides |
| `skill-paper-to-prd` | 下游：feature seed → PRD |

---

## 作者

Yi · 爱思考的伊伊子
[edu-ai-builders](https://github.com/edu-ai-builders) · 教育AI智造者
