# Research-Licence

科研项目的持续记录 skill：**新课题启动时提醒，任务前读记录，重要工作后更新，实验结论可追溯。**

显示名称：`Research-Licence`。技能标识及调用名：`research-licence` / `$research-licence`。版本：`v0.1.0`。

## 适用场景

- 新科研课题启动与建档。
- 续接已有研究、跨任务协作和交接。
- 理论、代码、实验分析、研究决策后的记录维护。
- 根据实际文件核对进度、成功与失败实验。

这是一套研究记录工作流，不提供任何特定学科的默认物理参数或求解器。本仓库只包含通用指令和模板，不包含原课题的研究数据、个人目录或论文附件。

## 快速调用

```text
使用 $research-licence，为这个新课题建立研究主记录。
```

```text
使用 $research-licence，先阅读当前课题的 Markdown，再分析本次实验；
完成后更新结果、失败原因、证据路径及下一步。
```

未安装 skill 时，也可以复制 [完整提示词](PROMPT.md) 使用。

## 安装

将整个 `skills/research-licence/` 文件夹放入当前 Codex 环境配置的技能目录。本次创建环境使用 `~/.codex/skills/`；若其他客户端采用不同技能目录，使用该环境实际发现的路径。

Windows PowerShell 示例，在本仓库根目录执行；目标已存在时先比较，不直接覆盖：

```powershell
$researchSkillTarget = Join-Path $env:USERPROFILE '.codex\skills\research-licence'
if (Test-Path -LiteralPath $researchSkillTarget) {
    throw '目标技能已存在，请先比较版本。'
}
New-Item -ItemType Directory -Path (Split-Path $researchSkillTarget) -Force | Out-Null
Copy-Item -LiteralPath '.\skills\research-licence' -Destination $researchSkillTarget -Recurse
```

安装后，在技能列表确认名称；若当前会话未刷新，可在新会话中显式调用 `$research-licence`。能否被自动选择取决于宿主的技能发现配置。

## 新课题提醒与日常维护

skill 默认保留自动发现。它被加载时会识别新课题并提醒一次；日常续做不会反复提示启动。

要在不同项目启动时也保留提醒，可把 [AGENTS 提醒片段](skills/research-licence/assets/AGENTS.research-snippet.md) 合并到个人或项目的 `AGENTS.md`。保留原有内容，不覆盖。全局与项目指令的加载、覆盖规则见 [Codex 官方 AGENTS.md 文档](https://learn.chatgpt.com/docs/agent-configuration/agents-md)。

这不是后台监听器，也不会自动同步到另一台设备。切换设备时需要携带 skill 和适用指令；远端实验结果必须回传后才可更新为已核验。

## 记录内容与证据

主记录覆盖用户要求的 14 项：背景与目标、Idea 演变、数学与证明、文献空白、数据处理、待开展实验、已完成实验、初步分析、失败结果、放弃想法、决策修改、用户约束、当前进度、下一步优先级。

实验记录关联实际代码版本、真实运行配置、输入数据、环境、日志、原始结果和后处理；保留失败及未知状态。详细规范见 [记录协议](skills/research-licence/references/recording-protocol.md)。

## 目录

```text
SCI-Research-licence/
├── README.md
├── PROMPT.md
├── GITHUB.md
├── .gitignore
├── LICENSE
└── skills/research-licence/
    ├── SKILL.md
    ├── agents/openai.yaml
    ├── references/recording-protocol.md
    └── assets/
        ├── RESEARCH_LOG.template.md
        ├── EXPERIMENT.template.md
        └── AGENTS.research-snippet.md
```

无需额外 MCP、API Key 或 Python 依赖；此 skill 不附带执行实验的程序。GitHub 仓库简介、topics 和提交信息见 [GITHUB.md](GITHUB.md)。

## 校验与发布状态

发行时使用 `skill-creator` 的 `quick_validate.py` 检查技能格式，并检查资源链接和模板覆盖范围。格式通过不等于已在所有科研场景做过行为验证。

仓库：[JeromeLiu06/SCI-Research-licence](https://github.com/JeromeLiu06/SCI-Research-licence)。本项目采用 [MIT License](LICENSE)；`Research-Licence` 为 skill 显示名称。
