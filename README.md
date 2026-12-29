# DSH Pad

兼容 DeepSeek Harness 的非官方安卓客户端，由 tian204232 独立维护，与深度求索及荣耀无隶属关系。

## 荣耀 Linux 版 1.7

**已有 DSH Pad 1.6 的用户**请打开原应用，在「安卓客户端有新版本」提示中点「立即更新」，或点底栏右侧的「客户端 1.6」手动检查。按安卓系统提示确认覆盖安装。请保留原应用和数据，避免丢失配对。此次升级保留现有 Linux 工作区和 Harness 本体，底栏「本体更新」用于另行更新 Linux 中的 Harness。

[下载 Linux 版 APK](https://github.com/tian204232/Harness-MagicPad/raw/main/apk/Harness-9.apk) · [版本与 SHA-256](./latest.json)

- 首次部署需要支持并已启用荣耀 Linux 实验室的 ARM64 平板。建议使用 Wi-Fi，在实验室中预留 2 GB 空间。
- 新设备打开应用，选择更新偏好后点「开始部署」→「复制指令并打开实验室」。打开 Linux 终端，按 Ctrl + Shift + V 或右键粘贴，再按回车。指令限时 10 分钟，仅供本机使用，请勿分享。
- 看到「DSH Pad 已连接」后，保留终端并切回安卓。向导会下载 Node.js 和官方 npm 本体，校验、试运行、配置自启动并配对。遇到已有安装时请改选「已有服务，直接连接」。全新实验室的完整安装流程仍待更多设备验证。
- 安卓包名为 `local.magicpad.harness`。应用只连接本机 `127.0.0.1:3080`，按需唤起荣耀 Linux 实验室。

## 隐私、许可与反馈

[隐私政策](./PRIVACY.md) · [开源许可与声明](./THIRD_PARTY_NOTICES.md) · [上游项目](https://github.com/deepseek-ai/deepseek-harness)

在应用启动页或底栏「关于」也可以离线查看这两份文档和修改更新偏好。下载后会核对包名、版本、签名、大小和 SHA-256，再交给系统确认安装。请在 [Issues](https://github.com/tian204232/Harness-MagicPad/issues) 反馈问题。请勿公开个人资料、配对链接、安装指令、密钥、聊天内容或日志原文。

本仓库用于发布安卓安装包、版本清单和使用说明。各组件遵循其相应许可。
