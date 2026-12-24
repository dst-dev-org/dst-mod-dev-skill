# 可选 Wiki 查询工具

仅使用可选知识检索或章节读取工具时加载。本文件不替代 [查询证据规则](query.md)；无环境／缓存时直接用 `rg` 和 Markdown，不为查询安装依赖或重建索引。

按[路径约定](paths.md)复用 K，确认 CLI 支持 `wiki.search` 或 `wiki.read`。传知识根 K，`--build`、`--max-bytes` 等参数放在子命令后。

```text
dst-toolbox --json wiki search "工具耐久" --knowledge-root "<K>" --limit 5
dst-toolbox --json wiki read "reference/components/finiteuses#典型接入" --knowledge-root "<K>"
```

CLI 读 `data.native_report` 和 `data.native_exit`。缓存过期时 CLI 退出 2，`code=index_stale`，原始退出码为 1。也可用工具仓 T 的旧脚本，传 Wiki 目录。

```text
python "<T>/scripts/tools/wiki/query_wiki.py" --wiki-root "<K>/wiki" search SetMaxUses
python "<T>/scripts/tools/wiki/query_wiki.py" --wiki-root "<K>/wiki" search "工具耐久" "装备加速"
python "<T>/scripts/tools/wiki/query_wiki.py" --wiki-root "<K>/wiki" read "reference/components/finiteuses#典型接入"
```

`search` 在工具内读缓存、筛名称／路径、摘要／别名、章节标题和明确标识符／条件。需求分为少量子目标，各用一个带引号的参数；骨架与机制共用默认 **5 个候选、16,000 UTF-8 输出字节**（原始报告含换行）。`--limit` 在 search 后。旧脚本的 `--max-bytes`、`--wiki-root`、`--build` 在 search/read 前。摘要最多 200 字符，条件最多 3 条／每条 300 字符，省略／裁剪有标记，不能据摘要直接生成实现。

默认缓存为 `K/output/wiki/index.json`，可在 search 后用 `--index` 指定。返回路径／章节及行区间、页类型、显式条件、状态、核验版本／程度、页面级证据入口和匹配依据；`--path reference/components/`、`--type cookbook` 筛范围，`--history` 才包含归档页。中文双字关键词是轻量匹配，排序分数不是适用概率；`matched_goals` 仅表示词汇命中，`uncovered_goals` 仅表示未返回词汇候选，已命中仍须核对功能和前提。

缓存检查覆盖所用知识分类的页面与导航新增／删除／内容哈希变化；stale 拒用旧候选。仅明确指定版本过滤时追加 `--build "<编号体系:指定版本>"`，只比较版本字符串。工具不核验源码行号／哈希或游戏行为，自动证据影响分析尚未实现。无命中／低覆盖／歧义／截断不是“没有实现”，缩小措辞、直查 Markdown 或定向查源码。

`read` 不依赖缓存，读取当前 Markdown，只输出 `path#anchor` 的真实行区间、元数据、适用条件／快速判断、父章节前提及验证记录／边界；最多 5 个目标共用字节预算，同页目标合并去重元数据和重叠区间。不自动跟读相关链接、其他案例或陷阱，需要时单独选其章节。超预算整项不返回并报告 omitted/truncated，保留代码完整性；缩小目标或显式增大预算。正文页缺二级“验证记录”或“边界与验证”时回读整页核对。导航也必须指定实际存在的章节，例如 `read "index/cookbook/index#起步、配置与调试"`。旧库按实际路径和标题替换。只知道文件名时直接读 Markdown。

原始退出码 0 表示工具已执行（仍可能无命中／截断），1 为 stale 拒用，2 为缺缓存／格式／路径／参数等工具错误；查询优先回到当前 Markdown／必要源码，不把 next 字段的 rebuild 提示当重建授权。
