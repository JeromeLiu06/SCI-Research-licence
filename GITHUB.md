# GitHub 上传基本信息

## 仓库字段

| 字段 | 可直接使用的内容 |
|---|---|
| Repository name | `Research-Licence` |
| 中文说明 | 科研项目持续记录 Skill：任务前阅读、工作后更新、实验全流程可追溯。 |
| 英文 Description | `A Codex skill for continuous research records: read before tasks, update after milestones, and trace conclusions to code, configs, logs, and results.` |
| Topics | `codex`, `agent-skills`, `research`, `reproducibility`, `research-workflow`, `markdown`, `experiment-tracking` |
| 首个版本 | `v0.1.0` |
| 首次提交消息 | `feat: add Research-Licence research recordkeeping skill` |
| 初次 Release 标题 | `Research-Licence v0.1.0` |
| 可见性 | 由仓库所有者选择 Public 或 Private |
| License | 尚未指定；发布前由仓库所有者决定 |
| 作者 / GitHub 用户名 | 使用仓库所有者的真实信息；本包未代填 |

## 可复制的 Release 内容

Research-Licence v0.1.0 提供科研课题的持续 Markdown 记录工作流：

- 新课题启动时提醒使用，已有课题任务前先读记录。
- 理论、代码、实验分析和重要讨论后主动更新。
- 14 项研究主题与实验明细模板。
- 代码、真实配置、日志、结果和后处理的证据链要求。
- 保留失败、负面结果、未知状态及决策演变。

调用：`$research-licence`。

## 上传范围

上传本目录中的 README、PROMPT、GITHUB、`.gitignore` 和 `skills/`。保留子目录结构，不要把 skill 内的文件全部摊平到仓库根目录。

独立建立或克隆目标仓库，再将这些内容复制进去。不要在包含其他研究项目、实验数据和个人记录的上级工作区直接执行 `git add .`。

创建 GitHub 仓库并提交本包不需要上传原研究课题的 CFD 数据、论文附件、个人 AGENTS 文件或本地安装记录。本次未创建远程仓库、提交、推送或公开发布任何内容。
