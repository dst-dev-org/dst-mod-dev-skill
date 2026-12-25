# 外部知识路径

知识库路径按本次明确指定优先，否则读取用户主目录 `~/.dst-wiki/config.json`；当前目录和 Skill 安装位置不用于推算知识库。不扫描整个磁盘，不自动 clone。需要共享知识又缺路径时一次确认，项目侧工作仍可继续；更新 Skill 不覆盖个人配置。

同会话已确认且未变化的 K／S／T 分别复用，不因流程切换或再次遇到链接而重读本文件、配置或重跑定位脚本。仅所需定位结果缺失、已知相关路径／配置变化或实际访问失败时重查相关项；T 已确认缺失／不可用的结果也复用，不重复尝试或提示安装。

上述两级仍无法确认路径或可用状态时，按下文尝试一次定位脚本检查。已确认用户未指定、配置也未记录 K 时，询问已有目录，不空跑脚本。尚无知识资产时，提供 [dst-wiki 知识仓](https://github.com/dst-dev-org/dst-wiki) 的 ZIP 下载或 clone 选项，仅按用户明确请求获取到指定绝对路径。

- 配置不存在，或有效配置对象中尚无 `knowledge_root`：用户明确指定 K 且检查通过后自动保存，简短告知保存位置；用户说明临时使用或不保存则跳过。缺索引等异常先按下文处理，不据此保存默认路径。
- 已有 `knowledge_root`：正常使用不重写；本次另指定路径只在本次生效，用户明确要求保存为默认位置或切换默认知识库时才更新。
- `toolbox_root` 仅实际需要、用户明确选定且检查有效后保存；更换已有默认值同样需明确要求。

用户限定只读或不保存时不写配置。首次保存可创建配置父目录和文件；已有有效 JSON 对象只合并需更新的字段，保留其他字段。配置损坏时保留原文件，按下文处理，不自动覆盖修复。保存失败时说明原因，继续使用本次已确认路径，不反复要求用户确认或阻断任务。

```json
{
  "knowledge_root": "<知识资产的实际绝对路径>"
}
```

使用前替换占位符，Windows 路径推荐 `/`。可选 `toolbox_root` 仅工程增强时使用。两个 Skill 共用用户配置，目标模组仍按当前任务定位，不在配置中固定。

确需工程增强且尚未取得工具箱时，向用户提供 [dst-toolbox 工具箱仓库](https://github.com/dst-dev-org/dst-toolbox) 获取地址，可下载 ZIP 或 clone；按用户请求取得并使用其指定的目标绝对路径，不自动安装工具或环境。

`K` 表示实际知识库根，根导航位于 `K/index/index.md`，旧库可用 `K/wiki/index.md`；所用路径为 `K/index/`、`K/wiki/`、`K/raw/current/scripts/`、`K/raw/current/BUILD.txt`、`K/output/`。缺索引先区分选错目录与不完整知识，不自动建共享库；明确只查已有源码可用定位脚本的 `-AllowUninitialized` 读取状态。源码缺失仍可读 Wiki 并报告证据缺口；用户指定历史快照时不切换当前版本。`S` 以宿主提供的当前加载 `SKILL.md` 的实际绝对路径所在目录为准，绑定当前 Skill 包；切换 Skill 时不沿用另一包的安装根。`T` 表示按需确认的可选工具箱根。这些是文档占位符，执行前替换为绝对路径，不当环境变量或 shell 宏。

## 可选 CLI

查询或处理资源时，可用当前 Skill 的 S 探测已安装的工具箱。按平台选一条，将 `wiki.read` 换成目标动作。同一动作与路径未变化时复用结果。

```bash
bash "<S>/scripts/find_toolbox.sh" --action wiki.read
```

```powershell
& "<S>/scripts/find_toolbox.ps1" -Action wiki.read
```

优先使用用户明确指定的可信程序（追加 `--cli "<可执行文件绝对路径>"` 或 `-Cli "<可执行文件绝对路径>"`），其次读取 `~/.dst-wiki/config.json` 的可选字段 `toolbox_cli`。两者都未提供时，macOS 查 `$HOME/.local/share/dst-toolbox/current/dst-toolbox`，Windows 查 `%LOCALAPPDATA%\dst-toolbox\current\dst-toolbox.exe`。指定路径或配置无效时不另找程序。不要从模组目录、PATH 或邻仓挑选可执行文件。`toolbox_root` 仍只指工程源码仓 T。

脚本只调用 `--json capabilities`，要求退出 0、单行 JSON、`passed=true`、`code=ok`、`report_version=1`、`cli_version` 至少为稳定版 `0.6.0` 且 `data.actions` 包含目标动作。探测成功时，用返回的 `cli` 绝对路径替换示例中的 `dst-toolbox`，路径独立传参（PowerShell 用 `&`），保留首个参数 `--json`。探测退出 2 时按 `code` 提示降级（`fallback=manual`）。无法执行脚本时也继续原有流程，不下载、不写配置。

## 知识路径检查

只有定位仍不确定且有显式路径或待解析的配置时，才按平台尝试一次随包检查。已知 K 用显式参数，否则由脚本读取配置。Windows 版用 PowerShell，macOS／Linux 版用 Bash 和 Python 3 解析 JSON。缺少工具时直接读配置并人工检查。

```powershell
& "<S>/scripts/resolve_paths.ps1"
& "<S>/scripts/resolve_paths.ps1" -KnowledgeRoot "<K>"
```

```bash
bash "<S>/scripts/resolve_paths.sh"
bash "<S>/scripts/resolve_paths.sh" --knowledge-root "<K>"
```

Bash 版指定工具箱、历史脚本目录或允许缺索引时分别用 `--toolbox-root`、`--source-root`、`--allow-uninitialized`。两版均只解析与检查指定／配置路径，不搜索未登记的知识根。

返回 Wiki 可用状态、源码结构与记录版本、输出路径及可选工具状态，不写配置或创建目录。记录版本不证明与本机安装一致或证据有效；显式 KnowledgeRoot 时不读配置，需要工具则另传 ToolboxRoot。可选工具路径失效不阻断基本使用；必要配置无效时指出实际文件／字段问题，不猜测其他位置，本次明确路径可绕过失效配置。

历史快照可加 `-SourceRoot "<历史快照>/scripts"`，读取其父级 BUILD.txt，不切换 current。其他环境按同一约定直接读取 JSON，无 PowerShell 也可使用；用户配置不是 harness 内建配置。访问受限时说明目录／能力限制，不将访问失败说成文件不存在。
