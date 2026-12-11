<p align="center"><img src="images/icon.png" width="128" alt="会话方舟"></p>

# 会话方舟 · 下载

Claude 桌面版、Codex 的会话备份工具：一键备份，换账号、换电脑后一键同步，接着聊。免费使用。

这个仓库只用来发布安装包。源代码公开在 [session-ark](https://github.com/QiuQiu0312/session-ark)。

## 下载

| 电脑 | 下载 |
| --- | --- |
| Mac（Apple 芯片：M1、M2、M3、M4…） | **[SessionArk-Mac-AppleSilicon.dmg](https://github.com/QiuQiu0312/session-ark-download/releases/latest/download/SessionArk-Mac-AppleSilicon.dmg)** |
| Mac（Intel 芯片） | **[SessionArk-Mac-Intel.dmg](https://github.com/QiuQiu0312/session-ark-download/releases/latest/download/SessionArk-Mac-Intel.dmg)** |
| Windows（安装版，装进开始菜单） | **[SessionArk-Windows-Setup.exe](https://github.com/QiuQiu0312/session-ark-download/releases/latest/download/SessionArk-Windows-Setup.exe)** |
| Windows（免安装版，双击就能用） | **[SessionArk-Windows-Portable.exe](https://github.com/QiuQiu0312/session-ark-download/releases/latest/download/SessionArk-Windows-Portable.exe)** |

不知道 Mac 是哪种芯片：点屏幕左上角苹果菜单 →「关于本机」，「芯片」一栏写 Apple 就选 Apple 芯片版，写 Intel 就选 Intel 版。

历史版本和每次的更新说明见 [Releases](https://github.com/QiuQiu0312/session-ark-download/releases)。

## 电脑要求

- macOS 12 或更新版本
- Windows 10 或 Windows 11，64 位（Windows 版刚做好，还在测试）
- 不需要另外安装任何运行环境

## 安装

**Mac**

1. 双击下载好的 `.dmg`，把「会话方舟」拖进「应用程序」文件夹。
2. 第一次打开时，如果提示无法验证开发者：
   - macOS 15 及以后：先点「完成」，再打开「系统设置」→「隐私与安全性」，往下拉，点「仍要打开」。
   - macOS 14 及以前：在「应用程序」里右键点「会话方舟」→「打开」→「打开」。

   安装包暂时没有苹果的开发者签名，所以系统会提醒一下，只有第一次需要这样做。

**Windows**

1. 双击下载好的 `.exe`。
2. 如果弹出「Windows 已保护你的电脑」，点「更多信息」→「仍要运行」。
   安装包暂时没有数字签名，所以 Windows 会提醒一下，不影响使用。

## 能做什么

- **Claude**（桌面 App「Code」栏的会话）：一键备份本机所有 Claude 账号的会话；换了账号，一键把会话同步到现在登录的账号。
- **Codex**（ChatGPT 桌面版里的 Codex）：几台电脑的会话合在一个备份库里，同一条会话以最新的为准；「同步到这台」把别的电脑上新的、更新过的会话合进来，这台原有的都留着。
- **局域网同步**：同一个网络里的两台电脑，配对一次以后，在要接着用的那台上点一下，就把另一台的最新会话拿过来。
- **网页导出**：把 ChatGPT、Claude 网页版的公开分享链接存成本地文件，可选 Markdown、网页（可打印成 PDF）、纯文本。
- **备份档案**：看备份里的每一条会话；每次同步都能一键撤销。
- **数字资产顾问**（1.3.0 起）：填上你自己的大模型 API（Claude，或 DeepSeek、通义千问、Kimi、智谱、豆包、硅基流动等），让它读你的备份，给项目和成长上的建议，也可以直接聊。顾问只读，不会改动备份里的任何东西；费用由你自己的 API 账户付。

## 数据安全和隐私

- 所有数据都在你自己的电脑上，不用注册账号。会话方舟自己不会上传任何东西。
- 只有你打开「数字资产顾问」、填了自己的模型 API 并开始提问时，顾问查到的聊天片段才会发给**你选的**模型服务商去分析（第一次打开会先说明）。发出去之前，看起来像密码、密钥的内容会先遮住。API Key 加密保存在你自己的电脑上。
- 备份只增不减：旧内容会另存一份，不会被覆盖。同步前会先列出要改哪些，确认后才动手；改错了可以撤销。
- 局域网同步只在你自己的两台电脑之间进行，要先输入配对码，传输全程加密。
- 网页导出只打开你自己粘贴的那条公开分享链接。

## 下载太慢？

GitHub 在国内有时会比较慢，可以换个时间再试，或者联系给你分享软件的人要其他下载方式。

## 说明

- 会话方舟免费使用。源代码公开在 [session-ark](https://github.com/QiuQiu0312/session-ark)，使用 PolyForm 非商业许可证：个人、非商业用途可以随便用、改、分享，**禁止商用**。
- 会话方舟是个人开发的第三方工具，和 Anthropic（Claude）、OpenAI（ChatGPT、Codex）没有任何关系。Claude、ChatGPT、Codex 是各自公司的商标。
