---
name: dst-mod-dev-skill
description: 为《饥荒联机版》（DST）模组接入 AI 开发环境、生成或补全 AGENTS.md、查询和维护项目记忆。结合项目实现与 DST Wiki 设计方案（SDD）、处理贴图与动画、检查资源引用、开发和调试模组、审查兼容性及游戏更新影响。支持跨模组联动、冲突避让、独立补丁与扩展开发。
license: CC-BY-SA-4.0
metadata:
  author: YingSP
  version: "1.0.0"
  category: game-modding
---

# DST 模组开发

先辨明交付物与目标。项目任务按用户路径和当前入口定位模组，遵守项目约定；切换模组重新定位，不沿用上个项目的记忆。仅问通用机制无需项目。按下表只读命中的流程，后续按缺口追加，复用已确认且未变化的内容。

| 用户想做什么 | 从这里进入 |
|---|---|
| 一句话接入 AI、补全项目开发入口 | [项目接入](references/initialize.md) |
| 了解项目、找已有实现、建立或整理项目 Wiki | [项目记忆](references/mod-wiki.md) |
| 查 DST 机制、Prefab、骨架或原版依据 | [共享知识查询](references/query.md) |
| 先出方案、写规格、按方案开发、修改功能 | [设计与开发](references/develop.md) |
| 图标、图集、动画、换皮、装备挂点或美术引用检查 | [美术资源](references/art.md) |
| 排查报错、不同步、性能问题或设计复现步骤 | [调试](references/debug.md) |
| 检查多模组兼容性、联动或避让冲突、开发独立补丁或扩展、复查第三方模组更新影响 | [第三方模组适配与扩展](references/mod-integration.md)，设计或实施时结合[开发流程](references/develop.md) |
| 审查常规改动、检查与原版的兼容性、判断 DST 更新影响 | [兼容性与版本适配](references/compatibility.md) |

查询、讨论、审查默认只读。只要方案就停在方案，明确要文档才按要求落盘。实施时按项目留档约定处理。普通开发仅写目标模组，不自动初始化或回写共享知识。游戏脚本只读，明确准备快照时才按[源码准备](references/prepare-source.md)处理。共享知识维护另走专门流程。

K 为共享知识根，S 为本包根，T 为可选工具箱。仅需定位时读[路径约定](references/paths.md)。本包可独立使用，普通任务不要求另一 Skill、Python、Rust、LuaLS 或工具箱。
