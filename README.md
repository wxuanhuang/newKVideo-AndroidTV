# newKVideo-AndroidTV

一个专为 [KVideo](https://github.com/KuekHaoYang/KVideo) 项目构建的Android WebView壳应用，旨在提供一个便捷的低webview版本老旧智能电视电视端入口（很多电视厂商会锁死系统webview更新，由于webview版本过旧导致不能正确解析渲染kvideo页面，页面会显示白屏）。本APP是一个预构建的公开版本，您只需配置您的KVideo站点链接即可开始使用。

## 🚀 主要特性

* **灵活配置**：APP本身不包含KVideo站点，您只需填入已部署并可访问的KVideo站点链接即可。
* **高级模式**：不提供特殊入口模式。
* **体验优化**：直接走多源搜索路径，搜索结果按源连接速度排序，显示相应海报更直观。
* **直播功能**：新增直播源配置功能，集成直播入口。
* **注意事项**：公开版使用随机签名，若有版本更新，请先卸载旧版本。

## 🛠️ 如何使用

1. **安装应用**：在 [Releases](https://github.com/wxuanhuang/newKVideo-AndroidTV/releases/tag/v1.0.0) 页面获取构建好的APK文件并安装到您的Android设备上。
2. **配置地址**：首次启动APP时，系统会引导您填入您的KVideo站点链接，直播源订阅地址连接，弹幕源地址。
3. **开始观看**：配置完成后，APP将加载您的KVideo界面和直播界面，您可以开始浏览和观看视频。

### 🔄 重置视频站链接

如果您需要更换或重新配置KVideo站点链接，只需重新进入设置界面，添加/删除/更改相应订阅源链接即可：

## ⚙️ 高级模式 (待集成)

## ⚠️ 注意事项

* **特殊情况说明**：**若依然显示白屏，请在本项目中留言反馈。附带信息请注明安卓版本和系统webview版本号！**

## 🙏 致谢

感谢以下开源项目提供核心支持：

KVideo: https://github.com/KuekHaoYang/KVideo
