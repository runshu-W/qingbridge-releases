[Back to QingBridge](README.en.md)　·　[简体中文](INSTALL.md)

# Install QingBridge on a Mac

No public installer is available yet. Follow this guide once you have an eligible build. You need Apple silicon and macOS 14 or later. No Terminal commands are needed.

[Setup guide](https://qingbridge.pages.dev/en/install) · [Beta status](https://qingbridge.pages.dev/en/#download)

## 1. Install

Check the source, version and file integrity against the [release page](https://github.com/runshu-W/qingbridge-releases/releases). Unzip the archive, drag 青桥 to Applications and open it there. Before updating, pause reception, quit the app and keep a backup of the old version.

The planned beta uses a local signature and is not notarized by Apple. If the only warning is that Apple cannot verify the developer or software, and you trust the source and have verified the file is intact, dismiss the warning. Go to **System Settings → Privacy & Security**, find 青桥 and choose **Open Anyway**. Follow the system prompts.

Stop if macOS reports malware, damage, a risk of harm to your computer or a device policy restriction. Stop if the option is unavailable. Keep system protections enabled. [Apple guidance](https://support.apple.com/en-us/102445)

## 2. Test WeChat messaging

1. Read the privacy policy and terms. Proceed only if you agree. Verify that any Keychain prompt is for 青桥.
2. Choose **先做微信自检** and click **获取二维码**. Scan with a separate test account. Cancel if prompted to replace an existing assistant.
3. Click **开始微信自检** and send `连接测试` in the linked assistant chat. Look for `微信已连通`.
4. Optionally send a non-sensitive sample photo and PDF. After the receipt, send `/files`, `查收` and `导出 PDF` in turn. Wait for each reply.
5. Click **暂停接收** on your Mac. Closing the window may leave reception active. Pausing clears self-check materials.

If there is no receipt, check that the Mac is awake and online, self-check is active and you are in the linked assistant chat. The alternate spelling `链接测试` also triggers a local receipt. If a model preview or billing prompt appears, cancel and pause. Check the mode in the setup guide.

## 3. Ask questions when ready

Leave self-check and open **设置向导**. Choose an eligible service, check your plan, extra charges, auto-reload and the sharing scope. Start receiving, then resend samples if needed.

If you see no reply, make sure your Mac is awake, online and receiving. Check **帮助与反馈 → 反馈诊断** before repeating a billable request. Use fictional examples when [reporting a public issue](https://github.com/runshu-W/qingbridge-releases/issues/new?template=feedback-en.md). Never post keys, QR codes or private data.

**Email feedback** · [runshu.wang@gmail.com](mailto:runshu.wang@gmail.com?subject=%5B%E9%9D%92%E6%A1%A5%E5%8F%8D%E9%A6%88%5D%20QingBridge%20feedback)

The developer receives feedback through Gmail and uses OpenAI’s Dot to identify feedback and send private alerts. Google processes incoming email. OpenAI may also process the sender address, subject, message, quoted text and attachments. Use fictional examples. Leave out credentials, verification codes, chat history, screenshots, private files and billing details.
