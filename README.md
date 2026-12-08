# DSH Workspace Archiving

一个用于 DeepSeek Harness 的工作区整理 skill：从会话记录中确认文件归属，将任务产出归档到有意义的目录；先备份，再整理，并检查临时目录里是否遗留正式结果。

## 安装

将本仓库放到 DSH skills 目录，目录名使用 `workspace-archiving`。默认路径示例：

```powershell
$skillPath = Join-Path $env:USERPROFILE '.dsh\skills\workspace-archiving'
git clone https://github.com/butterbowz1211-dsq/dsh-workspace-archiving.git $skillPath
```

如果目标目录已经存在，先备份并比较内容，避免覆盖自己的版本。若设置了 `DSH_HOME`，使用该目录下的 `skills/workspace-archiving`。

安装后在 DSH 中提出“整理这个工作区”“按任务归档文件”或明确指定 `workspace-archiving`。DSH 是否需要重新加载 skill 取决于所用版本。

## 工作方式

1. 清点工作区文件和目录，保留无法读取的目录。
2. 读取本机会话标题、最初任务和文件引用，确认归属。
3. 展示“文件 → 任务 → 保留产出”的映射，列出不确定项。
4. 获得用户对具体整理方案的确认后，备份将被移动或移除的内容。
5. 归档、检查临时目录中的唯一结果，并验证文件完整性。
6. 写入归档说明和恢复位置。

skill 不包含独立可执行程序，也不会自动运行文件操作；由 DSH 按 [SKILL.md](SKILL.md) 执行。

## 隐私和兼容性

公开版使用通用路径和示例，不含个人会话、工作区文件、API 密钥、私人接口或代理配置。它会指示代理在使用者本机读取 DSH 会话存储，**请不要把该存储或归档记录上传到本仓库**。

会话存储结构可能随 DSH 版本变化；字段缺失时应报告并确认，不应仅靠文件名猜测。该 skill 主要面向 Windows / PowerShell。
