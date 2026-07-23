# Output Template

Default to Chinese Markdown. Adapt headings to the user's requested format without removing order, evidence, element coverage, or uncertainty markers.

## Analysis basis

```markdown
# 分析依据与页面顺序

- 输入文件：列出 RP、导出物和截图。
- RP 读取情况：可读取的结构/交互，或无法读取的限制。
- 页面顺序依据：RP 页面树 / 截图上传顺序 / 文件明确编号 / 流程推断。
- 截图作用：页面、长页续图、弹窗或状态。

| 序号 | 页面/状态 | 对应文件 | 顺序依据 | 备注 |
|---|---|---|---|---|
| 1 | 页面名称 | 文件名 | 依据 | 主页面/续图/弹窗/状态 |
```

If order is inferred, add: `页面顺序根据业务流程推断，需由需求方确认。`

If RP content is unreadable, add: `当前需求备注主要依据原型截图或导出物生成，RP 文件中的部分结构与交互逻辑需要进一步确认。`

## Page section

Repeat this section in manifest order. Keep numbering continuous within each page and follow visual order.

```markdown
# 一、页面名称

> 分析依据：RP 页面/截图文件；页面状态或范围说明。

## 1. 页面用途

**需求备注：**

> 说明页面服务的角色、目标和核心任务；没有证据的业务目标标记为【待确认】。

## 2. 模块或元素名称

**需求备注：**

- 展示/输入：说明数据、格式或用途。
- 交互：说明触发条件、动作和结果。
- 校验：说明有证据支持的规则、时机和提示。
- 状态/权限：说明可见、可用、禁用或受限条件。
- 异常/反馈：说明加载、空、成功和失败行为。
- 【待确认】列出仍需决策的具体问题。

## 3. 下一元素名称

**需求备注：**

> 对单一、简单元素可以使用一个完整段落；不要为了套模板制造空条目。

## N. 页面流程与异常

1. 正常流程：触发 -> 输入/选择 -> 校验 -> 提交 -> 可观察结果。
2. 异常流程：失败条件 -> 页面反馈 -> 用户恢复方式。

## N+1. 页面验收要点

- 使用“前置条件 / 操作 / 预期结果”描述复杂或高风险行为。
```

## State and permission matrix

Include this only when the evidence contains states, roles, or status-dependent actions.

```markdown
## 状态与操作权限

| 状态/角色 | 查看 | 编辑 | 提交 | 删除/作废 | 其他操作 |
|---|---|---|---|---|---|
| 状态名称 | 是 | 否 | 受限 | 【待确认】 | 说明 |

### 状态流转

| 当前状态 | 触发操作 | 前置条件 | 下一状态 | 副作用/通知 |
|---|---|---|---|---|
| 草稿 | 提交 | 校验通过 | 待审核 | 记录提交人和时间【待确认】 |
```

Do not copy the sample values as facts. Replace them only with evidence-backed project data.

## Closing sections

```markdown
# 跨页面规则

1. 仅列出确实跨多个页面生效的共享规则。
2. 标明适用页面、状态或角色范围。

# 待确认事项

1. 【待确认】问题；影响页面/元素；需要谁提供什么决定。
2. 【待确认】问题；影响页面/元素；需要谁提供什么决定。

# 覆盖检查

- 已分析页面：数量及名称。
- 未匹配或无法读取的材料：无 / 列表及影响。
- 已覆盖状态：默认、弹窗、空、加载、成功、失败等实际存在的状态。
```

## Formatting rules

- Use Chinese numeral page headings (`一、二、三`) and Arabic element numbering unless the user specifies otherwise.
- Keep one meaningful element per note and one table column per note.
- Quote exact labels and messages only when legible in the evidence.
- Use concise paragraphs for simple controls and structured bullets for complex controls.
- Keep `【待确认】` visible at the start of the uncertain statement.
- Do not hide omitted pages behind phrases such as “其余页面类似”.
