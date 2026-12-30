---
title: 语音输入
description: 在任意文本框里用语音打字，对着 dassi 侧栏口述，或发送 Telegram 语音消息。语音在你自己的电脑上转成文字。
---

用说的代替打字。dassi 在你自己的电脑上把语音转成文字，所以音频不会上传，设置完成后离线也能用。

| 在哪说话 | 会发生什么 |
| --- | --- |
| 网页上的任意文本框 | 文字输入到光标所在的位置。 |
| dassi 侧栏 | 文字加入草稿。检查后点击 **Send**。 |
| Telegram 机器人 | 语音变成一个任务。dassi 执行并在 Telegram 回复。 |

所有套餐都包含语音功能。你需要已登录 dassi。

## 首次设置语音

第一次点击麦克风或按下语音快捷键时，dassi 会打开一个 **Type with your voice** 小窗口，带你完成三步：

1. **Allow microphone access。** 在 Chrome 的权限提示中选择 **Allow**。如果操作系统也询问，允许 Chrome 使用麦克风。
2. **Turn speech into text on this device。** 点击 **Enable offline dictation**。dassi 会下载所需的语音文件。只需下载一次，窗口里会显示下载大小和进度。

   ![Type with your voice 设置窗口：麦克风权限已打勾，第 2 步显示 Enable offline dictation 按钮，第 3 步是 Start talking](/images/voice-dictation/setup.png)

3. **Start talking。** 窗口会显示语音打字的快捷键。点击 **Done**。

   ![设置窗口的最后一步，显示语音打字快捷键和 Done 按钮](/images/voice-dictation/setup-ready.png)

设置完成后，关闭窗口就会开始录音，不用再点一次麦克风。如果在完成前关闭窗口，设置会暂停，进度会保留。再次点击麦克风即可接着完成。

语音功能需要电脑的显卡支持 WebGPU。如果不支持，设置窗口会显示 **Offline dictation can't run on this computer**。没有云端的替代方案，所以这台电脑上用不了语音。

## 在任意文本框里用语音打字

回邮件、填表单、回聊天消息，都可以不用打字。

1. 点击网页上的一个文本框。
2. 按下语音打字快捷键：

   | 平台 | 开始或结束 |
   | --- | --- |
   | Mac | **Option+Shift+Space**（`⌥⇧Space`） |
   | Windows / Linux | **Alt+Shift+Space** |

3. 页面底部会出现一个 dassi 小浮条。它先短暂显示 **Getting ready…**，然后显示音量条、计时器和停止用的快捷键。这时开始说话。

   ![网页上的示例回复表单，底部是 dassi 语音浮条，带音量条、计时器、停止用的快捷键和停止按钮](/images/voice-dictation/voice-typing.png)

4. 再按一次快捷键，或点击浮条上的停止按钮。dassi 会把文字输入到光标所在的位置。

不需要按住按键，侧栏也不会打开。没有取消按钮：改主意的话，停止后把文字删掉即可。录音达到[时长上限](#语言和录音时长)会自动停止。

dassi 每次还会把文字复制到剪贴板，替换掉原来的内容。如果页面没有接收文字，或者当时没有选中文本框，用 **⌘V** 或 **Ctrl+V** 粘贴。少数页面上 Chrome 不允许自动复制，这时浮条会显示一个 **Copy** 按钮。

快捷键在 Chrome 自己的页面上不起作用，比如新标签页、`chrome://` 页面和 Chrome 应用商店。Chrome 不允许扩展在这些页面上运行。

## 在侧栏口述

1. 打开一个 dassi 聊天，点击麦克风按钮 **Record voice**。

   ![dassi 输入框，Send 旁边是麦克风按钮](/images/voice-dictation/start.png)

2. 说话。录音时，输入框会显示音量条和计时器。

   ![录音中的输入框：取消用的 X、音量条、计时器和方形的 Finish recording 按钮](/images/voice-dictation/recording.png)

3. 点击方形的 **Finish recording** 按钮。文字会加入草稿，接在你已经输入的内容后面。

   ![输入框里是口述得到的草稿 Summarize this page in three bullet points，可以发送](/images/voice-dictation/draft.png)

4. 需要的话编辑一下，然后点击 **Send** 或按 **Enter**。

比如说：「用三条要点总结本页。」结束录音后这句话会出现在输入框里；发送后任务开始。

点击 **Cancel dictation**（X）丢弃录音。录音时保持侧栏可见：关闭或隐藏侧栏会取消录音。

### 使用侧栏快捷键

Chrome 处于前台时：

| 平台 | 开始或结束录音 |
| --- | --- |
| Mac | **Command+Shift+Space**（`⌘⇧Space`） |
| Windows / Linux | **Ctrl+Shift+Space** |

按一次会为当前标签页打开 dassi 并开始录音。再按一次结束录音，并把文字加入草稿。

两个快捷键写入的位置不同。这个写入 dassi。**Option+Shift+Space** 或 **Alt+Shift+Space** 写入网页。

## 发送 Telegram 语音消息

1. 在你希望 dassi 使用的 Chrome 配置文件中，通过 **Settings → Remote** [连接 Telegram](/zh/guides/telegram-remote-control/#连接-telegram-账号)。
2. 在同一个配置文件里设置好语音：完成一次设置窗口，或打开 **Settings → Models → Voice** 点击 **Enable offline dictation**。语音消息不会自己启动设置。
3. 保持电脑不休眠、在线，Chrome 在运行且 dassi 已登录。
4. 用已关联的 Telegram 账号打开 [@dassi_ai_bot](https://t.me/dassi_ai_bot)，发送一条语音。可以试试：「请回复 hello。」

   ![DassiBot 的 Telegram 公开页面，显示 @dassi_ai_bot、Start Bot 和 Open in Web](/images/voice-dictation/telegram-bot.png)

   链接会在浏览器中打开这个机器人页面。选择 **Start Bot** 打开 Telegram，或选择 **Open in Web** 使用 Telegram 网页版。连接账号后，在机器人对话里发送语音。

5. dassi 在你的电脑上把语音转成文字，作为任务执行，并在同一个 Telegram 对话里回复。

Telegram 语音一转成文字就会开始执行任务，没有草稿可以检查，所以语音要简短清楚，并且不超过[时长上限](#语言和录音时长)。

这段 Telegram 对话在 dassi 侧栏里是只读的。在 Telegram 里继续对话，或打开一个普通聊天来口述草稿。

## 教 dassi 认识你的人名和术语

如果 dassi 把某个人名、品牌或术语写错了，把它加到自定义词表里。

1. 在侧栏打开 **⋮ → Settings**。

   ![dassi 侧栏菜单，三点按钮标为 1，Settings 标为 2](/images/ollama-open-settings.png)

2. 选择 **Models**，找到 **Voice**。
3. 展开 **Custom vocabulary (optional)**，按正确的写法列出这些词，每行一个。

   ![Voice 设置：这台设备已启用离线语音，自定义词表里有三个示例词](/images/voice-dictation/settings.png)

也可以直接在聊天里对 dassi 说：「把 Lindqvist 加到我的语音词表。」

词表尽量短。输入框会显示已用的额度；混用多种语言时，词表越短效果越好。

## 音频只留在你的电脑上

dassi 在你自己的电脑上把语音转成文字。麦克风音频不会上传，录音也不会保存。设置完成后，没有网络也能用语音。Telegram 语音仍然要经过 Telegram 才能到达你的电脑。

转出来的就是普通文字。发送给 dassi 后，它和其他消息一样会发给你的 AI 服务商。语音转文字不消耗额度，也不需要 API key。用它发起的任务和其他任务一样计费。

## 语言和录音时长

dassi 会自动识别你说的语言，不需要选择。

每次录音都有时长上限，在文本框、侧栏和 Telegram 语音里都一样。当前的上限显示在 **Settings → Models → Voice**。

## 释放磁盘空间

要删除语音文件，打开 **Settings → Models → Voice**，点击 **Remove offline files**。之后想用语音时可以重新启用离线语音。

## 排查问题

| 问题 | 可以试试 |
| --- | --- |
| 设置窗口提示这台电脑无法运行离线语音 | 语音需要比较新的显卡：要支持 WebGPU 和 16 位浮点。没有云端的替代方案，所以这台电脑上用不了语音。 |
| 麦克风被拦截 | 在设置窗口点击 **Open microphone settings** 并允许访问。同时确认操作系统允许 Chrome 使用麦克风。然后再次点击 dassi 里的麦克风。 |
| 设置暂停了，或下载停住了 | 检查网络，再次点击麦克风，选择 **Resume**。进度已保存。如果始终下载不了，在设置窗口展开 **More options**，从另一台电脑导入文件。 |
| 空间不足 | 清理出一些磁盘空间，然后重新开始设置。 |
| 快捷键没反应 | 打开 `chrome://extensions/shortcuts`，检查 dassi 的 **Type with your voice in the current text box** 和 **Start or stop voice dictation in Dassi** 命令。如果和其他应用冲突，换一个快捷键。另外，语音打字在 Chrome 自己的页面上无法运行。 |
| 文字没有出现在文本框里 | 文字在剪贴板里。点击文本框后粘贴。 |
| Mac 上弹出了表情选择器 | 使用 **Command+Shift+Space**。**Control+Command+Space** 打开的是 macOS 表情选择器。 |
| 切换标签页后侧栏录音不见了 | 隐藏侧栏会取消录音。回来重新开始录音，并在结束前保持侧栏可见。 |
| 提示「No speech was recognized」或录音出错 | 确认连接并选中了正确的麦克风，然后录一句简短清楚的话。 |
| 人名或术语写错了 | 把它们加到[自定义词表](#教-dassi-认识你的人名和术语)。 |
| Telegram 语音没有回复 | 确认已关联的 Chrome 配置文件正在运行、已登录且在线，并且已在 **Settings → Models → Voice** 启用离线语音。在 **Settings → Remote** 检查连接。 |
