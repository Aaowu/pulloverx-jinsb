# PullOver-X 中文源

这是给 jinsb 的 JavaScript 源插件。源索引在 `repo.json`，可以直接把仓库的 `repo.json` 地址添加到 jinsb。

当前版本提供悬浮手柄、轻点开关、拖动展开、中文快速切换面板、分页应用列表和应用启动。应用列表走 `LSApplicationWorkspace`，交互走 jinsb 的 `UIApplication sendEvent:` 桥接，不创建额外 UIWindow，也不使用原版的原生私有注入链。
