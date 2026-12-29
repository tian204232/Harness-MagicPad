# DSH Pad 开源许可与声明

## 客户端与本体

DSH Pad 是个人维护的非官方安卓客户端，兼容 DeepSeek Harness，与深度求索、荣耀没有隶属、合作或授权背书关系。产品名称和商标属于各自权利人，用于说明兼容性和使用环境。

实验室版包含客户端、安装程序和本地说明文档，Node.js 及 Harness 由用户发起安装后从官网和 npm 单独下载。两版均使用系统 WebView，工作区页面由本机服务提供。

安卓独立版内置基于 DeepSeek Harness 0.4.0-rc.2 修改的分发包、Termux 项目构建的 Node.js 24.24.0 和依赖库。为兼容 Android，模块加载使用 Node 内部模块接口，文件锁和排他发布使用 Koffi 及 Android libc，附件用校验副本保留原件。独立版与上游发行包的运行环境和工具能力有差异。

独立版 APK 的 assets/NODE_NOTICES.txt 包含 Node.js 和原生依赖的许可。assets/dsh.zip 中的 THIRD_PARTY_PACKAGES.json 列出 npm 依赖版本、许可与来源，ANDROID_CHANGES.txt 说明兼容改动，KOFFI_LICENSE.txt 及各软件包目录保留相应许可及声明。

Termux 软件包源码
https://github.com/termux/termux-packages

独立版的 LibreOffice Kit 适配层 0.2.5 采用 MPL-2.0，未包含 LibreOffice 引擎。原始软件包及相应源码可从以下地址获取。
https://registry.npmjs.org/@deepseek-ai/libreoffice-kit/-/libreoffice-kit-0.2.5.tgz
https://github.com/deepseek-ai/dsh-libreoffice-kit

下列 MIT 许可适用于上游 DeepSeek Harness，不授予本客户端代码、图标或第三方商标的使用权。各项依赖适用其各自的许可。实际使用的组件和版本请以本机安装内容为准。

## 上游项目与资料

DeepSeek Harness 源码
https://github.com/deepseek-ai/deepseek-harness

上游许可原文
https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/LICENSE

上游第三方依赖声明
https://github.com/deepseek-ai/deepseek-harness/blob/master/THIRD_PARTY_NOTICES.md

上游品牌素材使用规范
https://github.com/deepseek-ai/deepseek-harness/blob/master/BRAND_GUIDELINES.zh.md

Node.js 许可和第三方声明
https://github.com/nodejs/node/blob/main/LICENSE

## DeepSeek Harness 的 MIT 许可原文

MIT License

Copyright (c) 2026 DeepSeek

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
