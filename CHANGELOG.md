# Changelog

## 0.1.2

- 兼容 DSH 0.4：`engines.dsh` 改为 `^0.4.0-rc.2`（原声明 `<0.3.0` 导致 0.4.0-rc.2 下整个 bundle 被拒绝加载）。
- 已对照 0.4 源码确认所用接口未变：`systemPrompt.section/getSectionOrder`、`tools.register`、`commands.register`、`workingDirectory.set`、`sessionTitle.rename`。

## 0.1.1

- 修复：`session_folder` 的工具结果读取失败（`content.some is not a function`）——`render` 现在返回内容块数组，而不是裸对象。
- 新增测试：校验 `render` 的输出形状。

## 0.1.0

- 首版：`session_folder` 工具、`/folder` 与 `/sf` 命令、双语系统提示注入。
- 目录名默认 `yy-MM-dd_HHmm`，同分钟重名自动加 `-2`。
- workspace 的 `_会话说明.md` 自动生成。
- 配置：`enabled`、`root`、`format`、`timezone`、`writeSessionNote`、`collisionSuffix`。
