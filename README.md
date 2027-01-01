# QingBridge 青桥

**在微信里，和 AI 接着聊。**　[English](README.en.md)

把一份旅行计划发到微信，问一句「第二天如果下雨呢？」。接着发语音改行程，最后把新计划存成 PDF。青桥在你的 Mac 上运行，手机端用微信助手单聊就能完成这些操作。

[安装与首次连接](INSTALL.md) · [邮件反馈](https://qingbridge.pages.dev/#feedback) · [公开反馈](https://github.com/runshu-W/qingbridge-releases/issues/new?template=feedback.md) · [版本发布页](https://github.com/runshu-W/qingbridge-releases/releases)

[中文官网](https://qingbridge.pages.dev/) · [微信对话演示](https://qingbridge.pages.dev/#demo) · [隐私政策草案](https://qingbridge.pages.dev/privacy) · [用户协议草案](https://qingbridge.pages.dev/terms)

## 公测准备中

目前这里提供说明和反馈入口，**尚未发布公开安装包**。请勿使用来历不明的镜像或代装服务。

| 使用前 | 需要了解 |
| --- | --- |
| 设备 | Apple 芯片 Mac，macOS 14 或以上。接收期间请保持 Mac 唤醒、联网。 |
| 连接 | 用自己的微信扫码。若提示替换已有助手，请取消，避免中断原连接。 |
| 费用 | 青桥本身免费。模型服务可能消耗你自己的套餐额度或按量计费。 |
| 语言 | 面向全球华语用户，应用界面以中文为主。可用范围取决于地区、账号和各服务的规则。 |

## 在助手单聊里试一试

- 先做微信自检。发送「连接测试」核对收发，无需登录模型。
- 发送测试图片和 PDF，输入 `/files` 查看材料。自检结束后在 Mac 点「暂停接收」。
- 需要问答时，退出自检，选择本版支持的服务，核对费用和发送范围，再次接收并重新发送材料。输入 `/page 2` 选择第二页，输入 `/all` 恢复全部页面。
- 用「导出 PDF」取回上一条回答。需要结束当前话题时发送 `/new`。

## 数据和反馈

微信负责收发。启用模型后，所选服务可能收到问题、语音转写、所选材料和相关上下文。请先阅读该版本的隐私政策与用户协议，只发送有权分享的内容。

**GitHub Issues 对所有人可见。** 请使用虚构示例，切勿提交账号、二维码、验证码、密钥、原始日志、聊天截图或私人文件。请勿在这里提交个人信息查询、删除请求或账单明细。

青桥由个人开发者 [runshu-W](https://github.com/runshu-W) 独立维护，与微信和模型服务商无隶属关系。本仓库用于公开分发和反馈，应用源码不在此发布。

**邮件反馈** · [runshu.wang@gmail.com](mailto:runshu.wang@gmail.com?subject=%5B%E9%9D%92%E6%A1%A5%E5%8F%8D%E9%A6%88%5D%20QingBridge%20feedback)

开发者通过 Gmail 接收反馈，并使用 OpenAI 的 Dot 辅助识别来信和提醒。Google 会处理邮件，OpenAI 也可能处理发件地址、主题、正文、引用内容及附件。请用虚构示例说明问题，勿发送账号凭据、验证码、聊天记录、截图、私人文件或账单。
