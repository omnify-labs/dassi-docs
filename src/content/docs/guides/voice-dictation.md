---
title: Voice dictation
description: Type with your voice in any text box, dictate into the Dassi sidebar, or send Telegram voice notes. Speech is turned into text on your own computer.
---

Talk instead of typing. Dassi turns your speech into text on your own computer, so your audio is never uploaded and voice keeps working offline once it's set up.

| Where you speak | What happens |
| --- | --- |
| Any text box on a web page | The text is typed where your cursor is. |
| Dassi sidebar | The text is added to your draft. Review it, then click **Send**. |
| Telegram bot | Your voice note becomes a task. Dassi runs it and replies in Telegram. |

Voice is included in every plan. You need to be signed in to Dassi.

## Set up voice once

The first time you click the microphone or press a voice shortcut, Dassi opens a small **Type with your voice** window. It walks you through three steps:

1. **Allow microphone access.** Choose **Allow** in Chrome's prompt. If your computer asks too, allow Chrome to use the microphone.
2. **Turn speech into text on this device.** Click **Enable offline dictation**. Dassi downloads the speech files it needs. You only do this once, and the window shows the download size and your progress.

   ![The Type with your voice setup window with microphone access checked off, the Enable offline dictation button on step 2, and Start talking as step 3](/images/voice-dictation/setup.png)

3. **Start talking.** The window shows the shortcut for typing with your voice. Click **Done**.

   ![The setup window on its last step, showing the voice typing shortcut and a Done button](/images/voice-dictation/setup-ready.png)

Once setup finishes, recording starts when you close the window, so you don't need to click the microphone a second time. Closing the window before it finishes pauses setup and keeps your progress. Click the microphone again to pick up where you left off.

Voice needs a computer whose graphics hardware supports WebGPU. If yours doesn't, the setup window says **Offline dictation can't run on this computer**. There's no cloud fallback, so voice isn't available on that computer.

## Type with your voice in any text box

Use this to write an email reply, fill in a form, or answer a chat message without typing.

1. Click into a text box on a web page.
2. Click the small microphone button in the box's bottom right corner, or press the voice typing shortcut:

   | Platform | Start or finish |
   | --- | --- |
   | Mac | **Option+Shift+Space** (`⌥⇧Space`) |
   | Windows / Linux | **Alt+Shift+Space** |

3. A small Dassi pill appears at the bottom of the page. It says **Getting ready…** for a moment, then shows a level meter, a timer, and the shortcut to stop. Start talking.

   ![An example reply form on a web page with the Dassi voice pill at the bottom, showing a level meter, a timer, the shortcut to stop, and a stop button](/images/voice-dictation/voice-typing.png)

4. Press the shortcut again, or click the stop button on the pill. Dassi types the text where your cursor is.

One-line boxes, such as search bars and most chat boxes, are too small to hold the button, so it waits at the right edge of the page instead. It shrinks to a dot while you type and comes back three seconds after you stop. It doesn't show for passwords, email addresses, or numbers, or while Dassi is working in the page. To hide it everywhere, point at the button and click the **×** on its corner, or turn off **Microphone button on pages** in **Settings → Models → Voice**, which is also where you turn it back on. The shortcut keeps working either way. On a page that puts a filter or fade over everything, such as Dark Reader's filter mode, clicking the button shows the shortcut instead of recording.

You don't hold the keys down, and the sidebar doesn't open. There's no cancel button: if you change your mind, stop and delete the text. Recording stops by itself when it reaches the [recording limit](#languages-and-recording-length).

Dassi also copies the text to your clipboard every time, replacing whatever was there. If a page doesn't take the text, or no text box was selected, paste it with **⌘V** or **Ctrl+V**. On a few pages Chrome doesn't allow the automatic copy, and the pill shows a **Copy** button instead.

The shortcut can't work on Chrome's own pages, such as the New Tab page, `chrome://` pages, and the Chrome Web Store. Chrome doesn't let extensions run there.

## Dictate in the sidebar

1. Open a Dassi chat and click the microphone button, **Record voice**.

   ![The Dassi message box with the microphone button beside Send](/images/voice-dictation/start.png)

2. Speak. While Dassi records, the message box shows a level meter and a timer.

   ![The message box while recording, with an X to cancel, a level meter, a timer, and a square Finish recording button](/images/voice-dictation/recording.png)

3. Click the square **Finish recording** button. The text is added to your draft, next to anything you'd already typed.

   ![The message box with the dictated draft Summarize this page in three bullet points, ready to send](/images/voice-dictation/draft.png)

4. Edit the text if you need to, then click **Send** or press **Enter**.

For example, say: “Summarize this page in three bullet points.” Finishing the recording puts that text in the message box. Sending it starts the task.

Click **Cancel dictation** (the X) to throw a recording away. Keep the sidebar visible while you record: closing or hiding it cancels the recording.

### Use the sidebar shortcut

While Chrome is focused:

| Platform | Start or finish recording |
| --- | --- |
| Mac | **Command+Shift+Space** (`⌘⇧Space`) |
| Windows / Linux | **Ctrl+Shift+Space** |

Press once to open Dassi for the tab you're on and start recording. Press again to finish and add the text to your draft.

The two shortcuts write to different places. This one writes into Dassi. **Option+Shift+Space** or **Alt+Shift+Space** writes into the web page.

## Send a Telegram voice message

1. [Connect Telegram](/guides/telegram-remote-control/#connect-your-telegram-account) from **Settings → Remote** in the Chrome profile you want Dassi to use.
2. In that same profile, set up voice: finish the setup window once, or open **Settings → Models → Voice** and click **Enable offline dictation**. A voice note never starts setup by itself.
3. Keep the computer awake and online, with Chrome running and Dassi signed in.
4. Open [@dassi_ai_bot](https://t.me/dassi_ai_bot) from your linked Telegram account and send a voice note. Try: “Please reply with hello.”

   ![DassiBot's public Telegram page showing @dassi_ai_bot, Start Bot, and Open in Web](/images/voice-dictation/telegram-bot.png)

   The link opens this bot page in a browser. Choose **Start Bot** to open Telegram, or **Open in Web** to use Telegram Web. Send the voice note from the bot conversation after connecting your account.

5. Dassi turns the note into text on your computer, runs it as a task, and replies in the same Telegram chat.

A Telegram voice note starts the task as soon as it's turned into text. There's no draft to review, so keep notes short and clear, and within the [recording limit](#languages-and-recording-length).

The Telegram conversation is read-only in the Dassi side panel. Continue it in Telegram, or open a normal chat to dictate into a draft.

## Teach Dassi your names and terms

If Dassi misspells a name, a brand, or a technical term, add it to your custom vocabulary.

1. In the sidebar, open **⋮ → Settings**.

   ![Dassi sidebar menu with the three-dot button marked 1 and Settings marked 2](/images/ollama-open-settings.png)

2. Select **Models**, then find **Voice**.
3. Open **Custom vocabulary (optional)** and list the words exactly as they should be spelled, one per line.

   ![The Voice settings with offline dictation enabled on this device and three example words in the custom vocabulary](/images/voice-dictation/settings.png)

You can also ask Dassi in a chat: “Add Lindqvist to my dictation vocabulary.”

Keep the list short. The field shows how much of its limit you've used, and shorter lists work better when you mix languages.

## Your audio stays on your computer

Dassi turns speech into text on your own computer. Microphone audio is never uploaded, and recordings aren't saved. Once setup is done, voice works without an internet connection. A Telegram voice note still travels through Telegram to reach your computer.

The transcript is ordinary text. When you send it to Dassi, it goes to your AI provider like any other message. Turning speech into text doesn't use credits or an API key. The tasks you start with it are charged like any other task.

## Languages and recording length

Dassi detects the language you speak, so there's nothing to choose.

Each recording has a time limit, whether you dictate in a text box, in the sidebar, or in a Telegram voice note. **Settings → Models → Voice** shows the current limit.

## Free up disk space

To remove the speech files, open **Settings → Models → Voice** and click **Remove offline files**. You can enable offline dictation again whenever you want voice back.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Setup says offline dictation can't run on this computer | Voice needs a fairly recent graphics chip: one that supports WebGPU with 16-bit floats. There's no cloud fallback, so voice isn't available on that computer. |
| The microphone is blocked | Click **Open microphone settings** in the setup window and allow access. Also check that your computer lets Chrome use the microphone. Then click the microphone in Dassi again. |
| Setup paused or the download stopped | Check your connection, click the microphone again, and choose **Resume**. Your progress is saved. If the download can't get through, Dassi switches to a mirror on its own. You can also open **More options** in the setup window and choose **Import files…** to install the model files from disk, such as from another computer. Dassi checks each file before using it. |
| Not enough space | Free up space on your computer, then start setup again. |
| A shortcut does nothing | Open `chrome://extensions/shortcuts` and check Dassi's **Type with your voice in the current text box** and **Start or stop voice dictation in Dassi** commands. Assign a different shortcut if another app uses the same keys. Voice typing also can't run on Chrome's own pages. |
| The text didn't appear in the text box | It's on your clipboard. Click into the box and paste. |
| Mac shows the emoji picker | Use **Command+Shift+Space**. **Control+Command+Space** opens the macOS emoji picker. |
| A sidebar recording disappeared after switching tabs | Hiding the sidebar cancels the recording. Come back, start a fresh recording, and keep the sidebar visible until you finish. |
| “No speech was recognized” or a recording error | Check that the right microphone is connected and selected, then record a short, clear sentence. |
| Names or terms are misspelled | Add them to your [custom vocabulary](#teach-dassi-your-names-and-terms). |
| Telegram doesn't reply to a voice note | Check that the linked Chrome profile is running, signed in, and online, and that offline dictation is enabled there under **Settings → Models → Voice**. Check **Settings → Remote** for the connection. |
