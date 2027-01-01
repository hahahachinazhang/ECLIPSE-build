# ECLIPSE 简体中文汉化（zh-CN）

本分支是 [palle00/ECLIPSE-build](https://github.com/palle00/ECLIPSE-build) 的第三方简体中文汉化版本，基于 ECLIPSE 2.1.0 制作。**不是官方汉化，也没有向作者仓库提交 PR。**

## 汉化范围

- **界面文本**：934 条，全部覆盖
  - 主菜单、继续游戏、星球选择、提示与更新日志
  - 设置页、暂停菜单、生产面板、生产链
  - 机器状态、停机原因、配方与超频提示
  - 逻辑字段与状态说明
  - 里程碑、钻探隧道、扫描器、维修站等提示
- **法典内容条目**：1507 条
  - 材料、建筑、液体、单位的名称与说明
  - 471 条 Wiki 正文（含矿物、材料、机器、单位、派系与战斗说明）
- **内置指南**：18 篇 Markdown 全部翻译
- 语言包共 **2441 个键**，约 300 KB，UTF-8 无 BOM

## 校验

- 对照上游 `translation_blueprint.properties`，缺失键 0
- `{0}` 等占位符不一致 0
- `[accent]`、`[]`、`[scarlet]` 等标签不一致 0
- `\n` 换行数量不一致 0
- 18 篇指南的行数、YAML 头、`!tip` / `!warn` / `!next` / `!check` 指令和 ID 均与英文原文一致
- zip 内部路径全部为标准 `/`，`eclipse/EclipseMod.class` 路径正确，完整性测试通过

## 文件说明

- `dist/eclipse-zhCN.zip`：可直接放进 Mindustry `mods` 目录的汉化版 mod
- `Languages/bundle_zh_CN.properties`：中文语言包
- `Languages/guides_zh_CN/`：18 篇中文指南
- `reference/bundle_en.properties`：原英文语言包快照
- `reference/translation_blueprint.properties`：上游英文翻译底稿快照

## 使用方式

1. 备份并移走旧的 `eclipse.zip`，避免和汉化版同时加载。
2. 把 `dist/eclipse-zhCN.zip` 放入 Mindustry 的 `mods` 目录。
3. 启动游戏，在 `设置 → ECLIPSE → 语言` 中选择中文，或选择“与游戏相同”。
4. 更改语言或字体后需要完全退出并重新启动游戏才会生效。
5. 字体建议保持“默认”。

## 继续维护

- 修改 `Languages/bundle_zh_CN.properties` 或 `Languages/guides_zh_CN/` 后，需要重新打包 `dist/eclipse-zhCN.zip`。
- 上游英文底稿位于 `reference/translation_blueprint.properties`，可用于核对新增键。
- 翻译时请保留 `{0}` 等占位符、`[accent]` 等颜色标签、字面 `\n`、`|`、`!tip` 等标记。

原始作者仓库：https://github.com/palle00/ECLIPSE-build
上游默认分支：`main`
