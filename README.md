# Pixiv Bookmark Plus

Pixiv 收藏夹助手 Plus 是一款 Tampermonkey 用户脚本。它将作品标签与已有收藏标签匹配，支持同义词归类、收藏搜索、批量整理和 JSON 备份。

本项目由 LightlyFloat 独立维护，基于 Ziqing19 的 [Label Pixiv Bookmarks 5.18](https://github.com/Ziqing19/LabelPixivBookmarks/tree/2398cb377ad012b47ab4ecdcdb24bc47e9aa06d4)，遵循 [MIT 许可](LICENSE)。

## 安装与更新

`1.0.1` 修复收藏页入口消失、写入失败仍提示成功、高级搜索条件错位及随机图片缓存跨公开范围复用的问题。脚本会在 Pixiv 站内跳转时识别本人的插画收藏页。若标签请求失败，点击“重新加载收藏夹助手”即可重试。

已安装 Plus 的用户可在 Tampermonkey 中检查脚本更新，确认版本为 `1.0.1` 后刷新收藏页。入口位于“主页、小说、收藏”这一行的右侧。

1. 在浏览器中启用 Tampermonkey。如果已安装原版，请先停用原版，避免两个脚本同时操作同一页面。
2. 打开[安装脚本](https://raw.githubusercontent.com/LightlyFloat/pixiv-bookmark-plus/main/pixiv-bookmark-plus.user.js)，在 Tampermonkey 中确认安装。后续更新由脚本管理器从本仓库检查和下载。
3. 登录 Pixiv，打开自己的插画收藏页并刷新。页面出现“添加标签”和“搜索图片”按钮，表示脚本已加载。

## 整理收藏

在“添加标签”中选择待处理的收藏范围和公开类型。已有收藏标签时，脚本会匹配作品标签。需要统一不同写法时，在同义词词典中为目标标签添加别名。点击“开始”后，脚本会写入收藏标签。

在“搜索图片”中输入标签或标题，可以查找收藏作品。批量修改前，可在 Tampermonkey 脚本菜单中启用“其他功能”，通过“备份收藏夹”导出 JSON 文件。

请在 [GitHub Issues](https://github.com/LightlyFloat/pixiv-bookmark-plus/issues) 提交问题，并注明脚本版本、浏览器和复现步骤。
