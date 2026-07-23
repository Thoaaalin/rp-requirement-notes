# RP 原型需求备注 Skill

一个可安装的 Codex Skill，用于读取 Axure RP 文件、Axure 导出物和原型截图，并按照 RP 页面树或截图上传顺序，生成面向产品、开发和测试的元素级需求备注。

## 能力范围

- RP 可读取时，以页面树确定页面名称、层级和顺序。
- RP 不可读取时，按截图上传顺序或明确编号降级分析，并说明限制。
- 同时使用 RP 与截图时，分别核对结构/交互和实际展示状态。
- 按页面和视觉顺序逐项说明字段、按钮、表格列、弹窗、状态及权限。
- 对缺失、冲突或无法证明的规则统一标记 `【待确认】`，不把常见做法当成既定需求。
- 输出正常/异常流程、状态流转、权限矩阵、验收要点和覆盖检查。

## 仓库结构

```text
rp-requirement-notes/
|- README.md
`- rp-requirement-notes/
   |- SKILL.md
   |- agents/
   |  `- openai.yaml
   `- references/
      |- analysis-rules.md
      `- output-template.md
```

内层 `rp-requirement-notes` 文件夹是完整 Skill；仓库 README 不属于 Skill 运行上下文。

## 安装

将内层 Skill 文件夹复制到 Codex Skills 目录：

```powershell
git clone https://github.com/Thoaaalin/rp-requirement-notes.git
$codexRoot = if ([string]::IsNullOrWhiteSpace($env:CODEX_HOME)) { Join-Path $env:USERPROFILE ".codex" } else { $env:CODEX_HOME }
$skillsRoot = Join-Path $codexRoot "skills"
New-Item -ItemType Directory -Force -Path $skillsRoot | Out-Null
Copy-Item -Recurse -Force .\rp-requirement-notes\rp-requirement-notes $skillsRoot
```

重新打开 Codex 任务后即可调用。

## 使用示例

```text
使用 $rp-requirement-notes 分析我上传的 .rp 文件和截图，按页面顺序生成需求备注。
```

```text
使用 $rp-requirement-notes 仅根据这些原型截图生成开发备注。严格按上传顺序，对不明确的规则标记【待确认】。
```

## 输入建议

- 最佳输入：`.rp` 文件 + 按页面顺序上传的完整截图。
- RP 无法直接读取时，可补充 Axure HTML/PDF 导出物。
- 弹窗、抽屉、校验失败、空数据等状态应分别提供截图。
- 有明确业务规则、角色权限或字段校验时，与原型一起提供，减少待确认项。

## 设计说明

Skill 采用纯 Markdown/YAML，无第三方运行依赖。主文件负责稳定工作流，参考文件承载详细分析规则和输出模板，便于后续独立维护，也避免把专有 `.rp` 格式的兼容性误写成确定能力。
