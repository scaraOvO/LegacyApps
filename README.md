# OpenChat for iOS 6

OpenChat 的 Safari 安装页。打开 [GitHub Pages](https://scaraovo.github.io/OpenChat/) 即可查看安装说明或下载 IPA。

站点只包含静态文件。发布新版时把 IPA 放进 `downloads/`，同步更新 `manifest.xml` 中的包 URL、Bundle ID 和构建号，再更新首页的版本号和下载链接。安装清单需要引用公开的 HTTPS URL。

OpenChat 1.3 面向 iOS 6.0 及以上的 ARMv7 设备。此安装包为临时签名，适用于已有越狱和 AppSync Unified 的设备。

安装清单采用 Apple XML property list 格式。GitHub Pages 对 `.xml` 返回 XML 类型，因此使用这个扩展名。
