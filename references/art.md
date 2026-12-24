# 模组美术资源

先读项目约定，确定目标模组、资源来源和目标文件。查询或评审只读。修改时保留原件，将候选文件、预览和报告放在不会打入工坊包的临时目录。验证后仅回填项目需要的资源。涉及 Lua 逻辑时结合[设计与开发](develop.md)。

## 确认工具可用

1. 优先使用用户指定的可信程序或已安装的 `dst-toolbox`。若已按[路径约定](paths.md)定位工具仓 T，可使用 `python3 -B <T>/cli/bin/dst-toolbox`。源码版需要原生工具时在 `--json` 后加 `--backend-root <绝对目录>`。不要从待检查的模组中加载工具。
2. 先执行 `dst-toolbox --json capabilities`。确认单行 JSON、`report_version == 1`、退出码为 0、`passed == true`、`data.actions` 含目标命令。再按需执行 `dst-toolbox --json doctor --for assets.audit` 等检查。SCML 编译额外指定 `--input-format scml`。同号开发版可能支持不同命令。
3. 无工具、无对应动作、依赖缺失或报告版本未知时，保留人工流程。比对项目现有文件、Lua 路径和 XML 元素，提示未核实的二进制内容、转换及客户端表现。无需安装另一个 Skill，也不自动下载安装、改配置或替换原件。

## 选择操作

以下为 `dst-toolbox --json` 后的参数示例。替换为已核实的路径与名称，输出父目录须存在，目标不得存在。

| 目的 | 调用与核对 |
|---|---|
| 找现有动作、挂件或图标 | `assets catalog MOD --query sword`，按 `next_offset` 续查。再用 `assets inspect weapon.zip --details` 核对 Bank、Build、方向、Symbol 与帧区间 |
| 图标和地图图 | `assets image input.png --preset inventory --padding 2 --out icons/sword.png`。先比对模组原图，可换用 `map`、`portrait` 或 `--size 128x128`。预设尺寸仅作起点 |
| 生成图集和纹理 | `assets atlas pack icons --name weapons --out atlas`，用 `assets atlas preview atlas/weapons.xml --out preview.png` 核对元素。单图用 `assets tex pack input.png --out sword.tex`，整目录用 `assets batch icons --to tex --out textures` |
| 静态挂件、简单动作或 SCML | `assets anim pack sword.json --out sword.zip`。创作清单中独立 Symbol 可省略动画，枢轴从左上向右下按像素计算。复杂工程输入改用 SCML。已有 ZIP 需要编辑工程时用 `assets anim unpack sword.zip --strict --out project`，先读损失报告 |
| 换皮或编辑 | 只换图优先 `assets build unpack sword.zip --out skin`，只改所需 PNG，再 `assets build pack skin/build.json --strict --out new.zip`。轨道调整可用 `assets anim edit sword.zip --animation idle --translate 2 -1 --out moved.zip`。修改共享枢轴影响多个动作 |
| 交付前复核 | `assets validate new.zip`，用 `assets anim render new.zip --sheet --out actions.png` 查看动作概览，用 `assets anim diff sword.zip new.zip --out delta` 核对动作和像素差异。仅 Build 的包不单独播放，须配套动作预览 |

## 资源引用与交付

- `assets audit MOD` 只读检查资源及 Lua 字面引用。检查 `data.issues` 中的相对路径、行号、严重程度和目标。对照 `Asset`、`SetBank`、`SetBuild`、`PlayAnimation`、`OverrideSymbol`、物品栏与地图注册。动态拼接、原版资源、同名包、部分解析和外部覆盖仍要回查。不要按 `unused_candidates` 删除文件。
- 退出码 1 先处理已确认的问题，2 核对参数、依赖和缺失证据。成功仍检查 `warnings`、`not_checked` 和 `artifacts`。差异比较成功只代表完成了比较，结合 `anim_preserved`、`first_difference` 和 `changed_pixels` 判断。拆分 Build 可能携带未选图片所在的整张纹理页。
- 复核图标透明边缘、播放时长、方向、装备挂点、遮挡和选取范围。需要客户端的项目按[游戏验证](debug.md#复现与验收)记录实测或待测，不用本机渲染代替游戏结果。
