# 准备本地 DST 源码

仅用户要求准备、更新或修复本地快照时执行写入步骤；普通使用按 [查询规则](query.md) 执行，无需先读本文件。PowerShell 准备不依赖 Python 或 Rust；以下是显式路径、历史快照或准备失败时的操作说明。

## 当前安装

K／S 已确认则复用，仅缺所需值时才读 [路径约定](paths.md)。以本 Skill 的绝对脚本路径执行；下面 S／K／安装路径须替换为实际绝对路径，三者可以位于不同盘符。`-GamePath` 优先于 `-SteamPath`，只检查实际采用的安装路径。

游戏／Steam 安装路径未明确时，先用只传 K 的命令，让脚本按平台的 Steam 安装位置与库记录尝试定位；定位失败才集中询问安装路径，不扫描磁盘。显式安装路径无效时报告该路径问题，不自动改用其他位置。

```powershell
& "<S>/scripts/setup_raw.ps1" -KnowledgeRoot "<K>"
& "<S>/scripts/setup_raw.ps1" -KnowledgeRoot "<K>" -GamePath "<本机 DST 安装目录>"
& "<S>/scripts/setup_raw.ps1" -KnowledgeRoot "<K>" -SteamPath "<Steam 根目录>"
```

```bash
bash "<S>/scripts/setup_raw.sh" --knowledge-root "<K>"
bash "<S>/scripts/setup_raw.sh" --knowledge-root "<K>" --game-path "<本机 DST 安装目录>"
bash "<S>/scripts/setup_raw.sh" --knowledge-root "<K>" --steam-path "<Steam 根目录>"
```

以上命令择一。Bash 版优先用 unzip，缺失时尝试 Python 3。

- 从本地 Steam 安装定位 `scripts.zip` 与 Steam buildid，不下载游戏或把远程分支当游戏版本。
- 同 build 且必需源码可用时跳过解压；同会话已检查且安装未变化时可复用，不逐条问题重复运行。
- 无需更新时只输出一行 Skip。查看定位路径与版本检查细节时，PowerShell 用 `-Verbose`，Bash 用 `--verbose`。
- 缺失或版本变化时先在临时目录完成解压与结构检查，再归档旧快照并切换 `raw/current/`。归档在 `raw/archive/`，同名冲突保留两份；失败保留可用旧快照。
- 修复同 build 的损坏源码时，PowerShell 用 `-Force`，Bash 用 `--force`，两者都先归档旧快照。普通查询不用这些参数。安装版本无法识别时记录 `unknown`，不能声称版本已核验或凭同名跳过。
- 实际解压后，按 [日志维护](maintain/maintain-log.md) 在本地 `wiki/log.md` 追加日期、准备版本和旧快照位置；Skip 不写日志，不更改知识页核验版本、fork pin 或 Wiki 索引。游戏脚本是证据，不能在其中实现模组修改。

## 已有与历史快照

`setup_raw` 只归档和切换，不自动删除历史快照。`raw/current/` 之外默认保留最近两个不同历史版本，空间不足时可只留一个。另行清理时保留任务仍依赖的版本，遇到并发切换或使用状态不明时暂停清理。

用户明确指定历史版本时，使用其目录与版本记录，不自动替换为当前安装；技术引用写实际路径。人工准备须有 `scripts/` 和 `BUILD.txt`，版本说明编号体系，不能把 Steam buildid 与其他 DST build 号混用。

找不到 Steam、安装或压缩包时，继续使用已有可读快照并说明版本与未完成的安装检查；快照也缺失时可读 Wiki，但必须说明源码兜底不可用及不能核验的结论。需要本机路径时再询问，不反复执行同一失败命令。
