# DST Mod Development Skill

在《饥荒联机版》模组项目中接入 AI、查项目记忆和共享 Wiki、写方案、开发、排错及检查版本影响。入口为 [SKILL.md](SKILL.md)，日常使用无需先读工程文档。

## 一句话开始

把本包完整放入宿主的 Skill 目录，目录名保持 `dst-mod-dev-skill`。在目标模组目录中直接说：

> 使用 dst-mod-dev-skill，帮我初始化这个模组的 AI 开发环境。

已有模组默认只补 `AGENTS.md` 与 `wiki/index.md`，沿用已有等价文档，不重构代码。后续可以直接问：

- 这个项目的容器过滤在哪里改，还要同步检查什么？
- 结合当前项目和 DST Wiki，给保鲜背包写一篇方案文档，先别改代码。
- 检查武器的图集、动画与手持挂点，按[美术资源流程](references/art.md)列出问题。
- 按方案实现，并给出远端客户端的验证步骤。
- 给另一个模组做独立扩展，怎么确认前置依赖和注册时机？
- 游戏更新后，检查我们对原版组件的修改有没有受影响。

查询和排查默认只读。无需初始化即可开发。项目记忆随模组管理，只有需要长期保留的事实才增补。发布前核对实际打包清单，避免把开发文档意外带入发布目录。

## 知识与环境

项目接入只需本包与项目。可用绝对路径指定共享知识仓，或在 `~/.dst-wiki/config.json` 配置 `knowledge_root`。首次明确指定并验证成功的路径按[路径约定](references/paths.md)保存，可声明临时使用。已有默认位置仅在明确要求时切换。没有源码也能利用已有知识，普通查询不运行源码准备脚本。

本包独立安装，不要求 dst-wiki-skill、工具箱、Python、Rust 或 LuaLS。可选的 `resolve_paths.sh` 定位脚本依赖 Python 3，缺少时可直接读配置。项目代码、方案和本地 Wiki 留在目标模组，提炼共享知识另行处理。

macOS 和 Windows 可按[可选 CLI](references/paths.md#可选-cli)自动发现已安装的 `dst-toolbox` 0.6.0 或更新稳定版。自定义位置可用 `toolbox_cli` 指定可信可执行文件的绝对路径。探测无需 Python，不修改配置，未安装时仍可直接读 Markdown。

<!-- dist:exclude-start -->
## 维护

- 使用[工程设计](docs/design.md)和[验收计划](PLAN.md)检查包内入口、链接、模板、示例脱敏与异地安装。只在隔离副本验证实际项目，不将项目标识或代码带入本包。
- CLI 探测、路径与源码准备脚本、共享日志规则的权威源在 dst-wiki-skill。修改公共文件后用工具箱 `sync_skill_helpers.py` 同步并核对[哈希清单](bundled-helpers.json)。独立安装不跳转到另一包。

<!-- dist:exclude-end -->

## 授权

原创内容采用 [CC BY-SA 4.0](LICENSE)，授权范围与例外见 [NOTICE](NOTICE)，外部贡献按[贡献约定](https://github.com/dst-dev-org/dst-mod-dev-skill/blob/master/CONTRIBUTING.md)接收。
