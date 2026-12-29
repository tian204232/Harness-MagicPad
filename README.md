# DSH Pad

兼容 DeepSeek Harness 的非官方 Android 客户端，面向已配置荣耀 Linux 实验室的平板。由 tian204232 独立维护，与深度求索及荣耀无隶属关系。

**当前版本 1.6**　[下载签名 APK](./apk/Harness-8.apk) · [查看版本和 SHA-256](./latest.json) · [隐私政策](./PRIVACY.md) · [开源许可与声明](./THIRD_PARTY_NOTICES.md)

## 从 Harness 1.5 升级

1. 保存草稿，打开原来的 **Harness**。在「安卓客户端有新版本」提示中点「立即更新」。如果曾点「稍后」，请点底栏右侧的「更新客户端 1.6」。
2. 按安卓系统提示确认覆盖安装。若被要求允许旧版 Harness 安装应用，请先核对应用来源。不要卸载旧版或清除应用数据。
3. 更新后桌面图标改为蓝色 **D**，名称改为 **DSH Pad**。首次打开可阅读随包文档，选择开启自动检查或仅手动检查。之后可在底栏「关于」中更改。

「本体更新」用于 Linux 中的 DeepSeek Harness，和安卓客户端独立。升级客户端不会升级、安装或重置 Linux 中的本体。旧客户端按版本编号查找安装包，因此保留原仓库地址和 Harness 开头的文件名。

## 使用条件

- 安卓入口需要同一台平板上已有的 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) Web 服务。它通过系统 WebView 加载 `127.0.0.1:3080`，可尝试唤起 Linux 实验室。APK 不包含 Linux 环境、Node.js 或模型服务。
- 本体更新需要在 Linux 中另行配置更新服务，并与本机安卓端配对。它通过 npm 查询官方发布版本。客户端从本仓库获取更新，核对包名、版本、签名、文件大小及 SHA-256，再交给系统安装。
- 适配目标为荣耀 MagicPad 2。其他设备或系统版本的行为可能不同。应用包名为 `local.magicpad.harness`，升级沿用原签名。

## 隐私与反馈

离线时可从启动页或底栏「关于」阅读隐私政策与许可原文。请在 [Issues](https://github.com/tian204232/Harness-MagicPad/issues) 反馈问题。该页面公开可见，请勿上传个人资料、配对链接、访问令牌、密钥、聊天记录或未经处理的日志。

本仓库仅用于发布客户端安装包、版本清单及使用说明。上游项目的 MIT 许可适用于相应的开源软件。
