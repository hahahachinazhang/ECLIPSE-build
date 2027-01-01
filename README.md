# ECLIPSE 中文汉化备份（zh-CN）

本分支是 [palle00/ECLIPSE-build](https://github.com/palle00/ECLIPSE-build) 的第三方中文汉化工作备份，**不是官方汉化，也没有向作者仓库提交 PR**。

## 当前状态：部分汉化

已保存的 `Languages/bundle_zh_CN.properties` 共约 337 条翻译，主要覆盖：

- 模块属性、机器状态与物流设置
- 波次扫描器、干扰阵列、维修站、机库等提示
- 部分建造示例、Codex 搜索/浏览/页面标签与提示
- 部分菜单、暂停和停机状态文本

尚未完成的部分主要包括：

- 材料、建筑、液体、单位的名称与说明（`item.*`、`block.*`、`liquid.*`、`unit.*` 等）
- 内置 Wiki 指南正文及大量 Wiki 条目
- 设置页大部分设置项和暂停菜单文本

未翻译的键会回退为英文显示，不影响游戏启动。

## 文件说明

- `Languages/bundle_zh_CN.properties`：中文语言包，可直接放入 mod 压缩包的同名路径
- `dist/eclipse-zhCN.zip`：已打包好的可安装测试版 mod，可直接放入 Mindustry 的 `mods` 目录
- `reference/bundle_en.properties`：上游英文语言包快照，用于后续对照翻译

## 使用方式

1. 备份并移走旧的 `eclipse.zip`，避免和汉化版同时加载。
2. 把 `dist/eclipse-zhCN.zip` 放入 Mindustry 的 `mods` 目录。
3. 启动游戏，在 `设置 → ECLIPSE → 语言` 中选择中文，或选择“与游戏相同”。

## 继续汉化的建议

继续翻译 `reference/bundle_en.properties` 中尚未覆盖的键，写入 `Languages/bundle_zh_CN.properties`，注意保留 `{0}`、`{1}` 等占位符和 `[accent]` 等颜色标记，重新打包后再进游戏验证。

原始作者仓库：https://github.com/palle00/ECLIPSE-build
上游默认分支：`main`
