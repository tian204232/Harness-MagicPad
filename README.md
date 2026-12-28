# Harness for MagicPad

用于荣耀 MagicPad 的个人安卓客户端，连接平板上已有的 DeepSeek Harness 本机 Web 服务。这是非官方客户端，与 DeepSeek 和荣耀无隶属关系。

## 下载和更新

[查看最新版及 SHA-256 校验值](./latest.json) · [下载已签名的 APK](./apk/)

打开应用即可检查客户端更新。点「更新客户端」后，应用将核对文件长度、SHA-256、包名、版本和签名，再交给安卓系统确认安装。保持原有签名覆盖安装可以保留应用数据。系统可能要求允许 Harness 安装应用。

## 使用条件

- 适用于已配置荣耀 Linux 实验室和 DeepSeek Harness 本机服务的平板。仅安装 APK 不会安装 Linux、Node.js 或模型服务。
- 客户端连接 `127.0.0.1:3080`。本体升级功能需要额外配置本机更新服务并完成设备配对。
- 安卓入口从这个仓库检查客户端更新。已配对的本机更新服务独立检查 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 的 npm 版本。

这个仓库只发布客户端安装包、版本清单和使用说明。请勿在公开问题或评论中粘贴连接链接、配对码、API 密钥或聊天记录。
