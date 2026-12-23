<p align="center"><img src="https://raw.githubusercontent.com/li-peifeng/Yori/main/assets/Yori.svg" width="112" alt="Yori"></p>

<h1 align="center">Yori 源插件</h1>

<p align="center"><strong>Media, Made Better.</strong><br>Your Own Resource Index<br>你的专属智能媒体资源库。</p>

[Yori](https://github.com/li-peifeng/Yori) · [使用指南](https://github.com/li-peifeng/Yori/wiki) · [Telegram 交流群 @yorionly](https://t.me/yorionly) · [发布频道 @yori_releases](https://t.me/yori_releases)

这里提供 **Yori 影片数据源** 的 JSON 规则和 JavaScript 脚本。要从 Emby 菜单提交影片，请在 Emby 安装 [Avdb Magic Tools](https://github.com/li-peifeng/AVdb-Only/wiki/Emby插件)。

## 安装和启用

1. 打开 Yori「数据源 → 影片数据源 → 管理源插件」，在「GitHub 插件仓库」按名称或 ID 搜索并下载。也可以从 [plugins](plugins/) 下载单个 JSON 或 JS 文件，用「导入插件」打开。
2. 核对 ID、版本和支持的影片类型，点击「确认安装」或「确认更新」。正常重启 Yori 后，回到管理页检查「当前运行」的版本和「已加载」状态。
3. 在来源卡片启用插件，按需填写地址和凭据，再将它加入相应影片类别的优先级并保存。手动任务和监控目录若使用独立配置，也要在各自配置中启用和排序。
4. 在管理页用「测试搜索」「测试获取」检查已保存的全局配置。详见[源插件安装与回退](https://github.com/li-peifeng/Yori/wiki/源插件使用与规则)和 [JavaScript 完整示例](https://github.com/li-peifeng/Yori/wiki/JavaScript源插件示例)。

## 发布插件

1. 准备一个 UTF-8 的 `<id>.json` 或 `<id>.js`，最大 256 KiB，使用插件接口 `api_version: 1`。JS 文件以 `/* Yori-provider` 元数据注释开头。已发布的旧格式文件仍可导入，无需重打包。新来源的 ID 以 `plugin_` 开头，使用小写字母、数字和下划线，总长度 8～64 位。
2. 使用三段数字版本号，例如 `1.0.0`。更新同一插件时保留 ID 并提高版本号。
3. 把单个插件文件压缩为 ZIP（可套一层文件夹，ZIP 不超过 512 KiB），上传到主分支的 [install](install/) 目录。ZIP 中的 macOS 与 Windows 压缩附带元数据会自动跳过。
4. [GitHub Actions](https://github.com/li-peifeng/Yori-Plugins/actions) 将插件文件放入 `plugins/<id>/<version>/`，更新 [catalog.json](catalog.json)，并从 `install/` 移除已部署的 ZIP。安装器下载时核对清单中的 SHA-256，再按当前 Yori 的接口校验插件。

清单为每个 ID 展示最高版本，旧版本仍可从相应目录下载。已发布版本的内容固定，内容有变时请使用新版本。部署失败的 ZIP 保留在 `install/`，可在 Actions 日志中查看原因，替换 ZIP 后重新触发。GitHub Actions 解压和读取元数据，插件规则由 Yori 在安装预览时验证。
