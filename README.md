# 智己 LS6 车联

**开发中 · 个人自用 · 仅在 2025 款智己 LS6 上进行实车测试**

我为自己的 2025 款智己 LS6 做了这个项目，希望让 iPhone 通过原厂 ICCOA CarLink 在车机上显示 CarPlay 画面，并支持触控回传。

同为 **2025 款智己 LS6** 的车主欢迎试用。即使是同款车，车机系统版本和手机环境也可能影响连接。目前尚未测试其他年款或车型。

## 测试进展

| 测试环境 | 当前结果 |
| --- | --- |
| 安卓平板运行 MiAuto | 已通过局域网直连显示 CarPlay 画面 |
| 2025 款智己 LS6 实车 | 正在排查蓝牙连接和配对问题，尚未确认实车出画及触控回传 |

## 同款车主试用

请在停车后测试。可从 [GitHub Actions](https://github.com/lllo-olll/CarWithin-LS6/actions) 中打开成功的构建，下载仍在保留期内的未签名 IPA 压缩包。安装需自行签名，本机 CarPlay 需要有权使用的配件身份。仓库不提供签名证书或配件身份文件。

V8 在蓝牙搜索页提供 6 种连接模式。建议从模式 1 开始，每次只切换一个模式。反馈时请注明车机系统版本、iOS 版本、模式编号和卡住的步骤。请勿上传私钥、证书、配对码或未经脱敏的日志。

## 项目来源

本仓库保存[构建脚本和适配修改](.github/workflows/ios.yml)，构建时拉取 [CarWithin](https://github.com/xmz28/CarWithin) 源码，并使用 [OpenXPlay-Stream](https://github.com/OpenXPlay/OpenXPlay-Stream) 组件。感谢上游开发者。本项目由车主个人维护，与智己汽车官方无关。
