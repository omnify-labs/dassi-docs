---
title: What's New
description: Release notes and recent updates to dassi.
---

Stay up to date with the latest dassi features, improvements, and fixes.

---

## v0.121.0

### Lifetime: $149 once

Lifetime is a new way to buy Dassi. You pay $149 once and get 2,000 AI credits to start, then 16 a day like Free, plus scheduled tasks and 10 remote tasks at once from ChatGPT or Claude. You can add a monthly plan on top, and someone whose monthly plan has ended can buy Lifetime afterward. See [plans and billing](/reference/plans-and-billing/).

### A clearer plan page

The plan page on app.dassi.ai shows what each plan adds to the one before it, how many of its credits are a bonus, and what that saves compared with buying the credits separately. Pro's four credit amounts sit side by side instead of in a menu. **Compare all plans** opens the full table on dassi.ai/pricing, and a link from that page opens the plan page on the plan you picked. The credits each plan gives haven't changed.

### Free is 16 credits a day everywhere

Free is now 16 AI credits a day in every country, with nothing extra at the start. The separate rule for India is gone. Accounts that still have older free credits keep them. A task on the free plan stops when the balance is used up.

### Scheduled tasks need a paid plan

On a free account, an active schedule is paused the next time it comes due, and the schedule says why. Choose a plan, then resume it. See [scheduled tasks](/guides/scheduled-tasks/).

### Dassi knows when a tab was reloaded or stopped responding

When Chrome unloads a background tab to save memory, Dassi reloads it before working in it. Dassi now knows this happened, and won't click or type there until it has looked at the page again, so it doesn't assume a half-filled form is still there. When a page stops answering, Dassi says so instead of repeating a generic timeout.

### Tools from embedded pages are labeled

Tools offered by an embedded page from another site are now labeled with that site. Dassi calls them only if the site belongs to the task.

---

## v0.120.0

### Lite, Pro, and a flat Team plan

The plan page now sells Lite ($8 a month, 1,000 credits), Pro, and Team ($599 a month for up to 50 users and 60,000 shared credits). Pro is one plan with a choice of monthly credits: 4,000 for $25, 9,000 for $50, 20,000 for $100, or 40,000 for $200. Teams no longer pay per member, and joining a team that already has 50 users is refused with a pointer to Enterprise. The Developer plan and Developer License are closed to new buyers; people who have one keep their price and renewals. See [plans and billing](/reference/plans-and-billing/).

### Your own API keys and local models are free

Every account can use its own API keys, connected subscriptions, and local models with no plan and no end date. Before, that needed a plan after the first 7 days. The one-time free credits are unchanged.

### 16 free AI credits a day

An account without a paid plan gets 16 AI credits a day once its one-time free credits, or its ended plan, are used up. Unused daily credits don't add up. If a task went over your balance, the next daily credits pay that back first. An account whose device already used the one-time free credits gets none.

### Remote tasks at once depend on your plan

ChatGPT, Claude, and other AI apps can now have 1 task queued or running at once on Free, 3 on Lite, and 10 on every other plan, for each person on a team. It was 20 for everyone. A task over the limit is refused with the limit and a link to the plan page. Redirecting a running task doesn't count as another one.

### A team's failed payment says why

When the bank refuses a team's payment, the owner sees the amount, the card, and the bank's reason, with a button that opens Stripe's page to pay that invoice. It shows in the side panel and on the **Account** page of app.dassi.ai, and one email per invoice goes to the owner. Members see that the team's credits are paused and whom to ask. Credits still pause as soon as a renewal fails.

Two billing fixes go with this: a canceled plan's credits are now removed even if our credit service was unreachable when the plan ended, and a team that pays after a failed renewal always gets its monthly credits back.

### Connect Dassi from ChatGPT in three steps

Someone who finds Dassi in ChatGPT now signs in, adds Dassi to Chrome and allows access once, then lands back in ChatGPT ready to go. Setup uses the normal app.dassi.ai sign-in, and Chrome returns to the setup page after installation. On a phone, in Safari or Firefox, or when Chrome is on another computer, you can approve the AI app first and it hands you the setup link. A request that ran out of time (10 minutes) tells you to choose Connect again.

### Sign in with ChatGPT from the side panel

Eligible people using Dassi credits can choose **Sign in with ChatGPT** in the side panel. Signing in selects GPT-6.1 Sol for the next task. Closing the offer dismisses it for this Dassi account on this device.

### Dassi no longer reviews finished chats in the background

Once a day, Dassi reread finished chats to save reusable helpers for the sites in them, and that used credits. That review is gone. Helpers already saved keep working, and Dassi can still save one during a task.

### Snapshots reach into nested iframes

A snapshot now shows what's inside iframes within iframes, up to four levels deep, and Dassi can click, fill, and wait for the elements it finds there. If a frame, or one around it, loads another page or is removed, its refs stop working at once and the error asks for a new snapshot. Snapshots of pages with nested iframes take longer, in proportion to the number of frames.

### Going back to a page keeps its element refs

When Dassi goes back or forward and Chrome still has the page in memory, the refs from its last snapshot work again, so Dassi can continue without a new snapshot. `navigate` says so with `(refs valid)`, and it now waits until the page has changed, for at most 10 seconds.

### Shorter, more focused snapshots

While a modal dialog is open, `browser_snapshot` shows only the dialog and says so on the page's first line. Pass `ignoreModal: true` to include the page behind it. Snapshots are also shorter: text split by inline tags is one line, text that repeats its control's name is gone, and invisible characters are stripped. `refs` lists only the refs shown in the text, controls whose rows share a long beginning get hints that show where the rows differ, `urls: true` prints link targets, and `delta: true` also returns the edit as separate `hunks`.

### More reliable clicks, searches, and waits

Clicking or checking a checkbox or radio that the page hides behind a styled label now presses the label, once. A native checkbox or radio covered by a link, button, or wrapper is refused, and a control's own `::before` or `::after` no longer counts as a cover. Clicks scroll only as far as needed and reach targets inside smooth-scrolling containers, clipped iframes, and shadow DOM scrollers. `browser_find` also searches open shadow roots, and pages with form fields named like `id` or `children` no longer break clicks or searches.

`wait_for` can now wait for an element to exist while hidden (`selector_attached`) or to leave the page (`selector_detached`), and accepts `xpath=`, `text=`, and snapshot refs such as `@e5`. An invalid selector or unknown ref fails at once instead of using up the timeout.

### Actions wait for scrolling to stop

After a click, key press, or scroll, Dassi waits until the page stops scrolling before it looks again, up to 3 seconds. Cmd+A selects everything on macOS, scrolling works inside web components and continues to the page when an inner box reaches its end, and a key press that opens two dialogs in a row no longer hangs.

### Faster recovery from crashed pages and vanished iframes

A command to a page that crashed, or to an iframe removed while the command ran, now fails at once and says why instead of holding up the tab until a timeout. `console` and `errors` also include cross-origin iframes such as payment forms and embedded editors.

### Tab recordings survive navigations

A recording no longer ends when the page navigates or an image takes longer than five seconds. It repeats its last image and carries on. Stop no longer waits for an outstanding image, and for a recording that already ended, for example at the 120-second limit, it returns the saved file.

---

## v0.119.0

### Turn off the microphone button from the page

Point at the microphone button in a text box and click the **×** on its corner to turn it off on every page. **Settings → Models → Voice → Microphone button on pages** turns it back on. The keyboard shortcut keeps working while the button is off. See [voice dictation](/guides/voice-dictation/).

### The first microphone click starts voice typing

When the first click on a microphone button had to install the offline speech files, the click was forgotten and you had to click again. Now recording starts as soon as you close the finished setup window. Leaving the page during setup no longer closes a window that's still installing.

### Dassi Pro uses fewer credits for uncached input

Dassi Pro's rate for uncached input is lower, so the same tasks use fewer credits. Cached input, output, plan credits, and pricing with your own API keys are unchanged. See [plans and billing](/reference/plans-and-billing/).

---

## v0.118.2

### One place to sign in

Settings and the side panel now show the same **Log in to dassi** screen, and both open the login window on app.dassi.ai. The extension's own Google, email-code, and password forms are gone, so there's one sign-in to learn. A signed-out panel no longer has a message box.

### app.dassi.ai keeps its own session

Signing in on app.dassi.ai signs the extension in, and signing out on either side signs out both. If you're signed in today, you stay signed in. When the extension is on a different account, the page says so and offers **Switch account** instead of quietly using that account. If the extension fails to sign out, the login page says so and offers **Sign out**.

### The sign-in form shows at once

In a browser where nobody has signed in to app.dassi.ai, the sign-in form now appears right away instead of after a few seconds. The page still looks for an existing account and opens signed in when it finds one.

---

## v0.118.1

### app.dassi.ai no longer waits for the extension

app.dassi.ai used to open on "Reconnecting to dassi…" and hide everything whenever the extension took more than five seconds to answer, which a slow connection was enough to cause. The page now always shows. Schedules, the result of each run, and the home suggestions come from your account, on any device. Only this browser's own tasks need the extension. When it's missing, too old, or was just updated, the page says so in their place, and when it's slow the last tasks stay on screen.

### Whole results for scheduled runs

The result of a scheduled run is now kept whole, up to 20,000 characters, instead of the first 500. A run you stopped shows as stopped on every device. See [scheduled tasks](/guides/scheduled-tasks/).

### Older skills with a colon in the description upload

A skill whose description has a colon in it used to be refused by your account. It now uploads. See [skills and context](/guides/skills-and-context/).

---

## v0.118.0

### Skills on app.dassi.ai

**Skills** is now in the left menu of [app.dassi.ai](https://app.dassi.ai). It lists your skills and each team's, and every skill has a **Run** button that puts it in the task box so you can add details before sending. You can also write a skill, edit it, choose who can use it, import one from a `SKILL.md` file or a `.zip`, copy a team's skill, and delete one. Publishing a skill for customers moved here from the Library, to the skill's own page. After a save, the extension refreshes its copy, so your next task uses the change. See [skills and context](/guides/skills-and-context/).

### Memory on app.dassi.ai

Settings has a **Memory** page with what Dassi should always know, plus notes for individual websites, which Dassi reads only on those sites. Until now, website notes could only be written by asking Dassi. It's the same memory the extension uses. Notes a browser kept from before accounts now reach your account when the panel opens.

### Settings on app.dassi.ai

The left menu now shows your name and remaining credits. Click it to open **Settings**, with three pages: **Account** (credits, plan, team, invites, redeeming a code, signing out), **Connections** (the apps Dassi can use, and where you can use Dassi: ChatGPT, Claude, Telegram, WhatsApp), and **Browsers** (every browser with Dassi, whether it's online, and a button to open that browser's settings). The browser list moved here from Account and Scheduled.

### Shorter extension settings

The extension's settings are now **General**, **Models**, **Connections**, and **Files**. **Memory**, **Skills**, and **Apps** are links to app.dassi.ai, where you edit them. Those pages are in English only. Importing a skill from a web address is gone; import its file instead. A skill made on one device with the same name as a different skill in your account used to stay on that device until renamed; it now uploads as `name-2`.

### Dassi can turn AI-app access on or off

Asked to "set up remote access for ChatGPT", Dassi used to look for a settings page it can't open and give up. It can now read and change whether ChatGPT, Claude, and other AI apps may run tasks in this browser. The only thing it can change is that on/off switch, the same one as on app.dassi.ai/connect. An AI app still has to be added and approved with your Dassi account, and Dassi tells you where to do that.

---

## v0.117.0

### Settings in seven short pages

Settings now has seven pages, laid out like System Settings on a Mac: your account at the top of the sidebar, then **General**, **Models**, **Connections**, **Skills**, **Memory**, and **Files**. Each is one column of grouped rows.

**Account** shows your credits, plan, and renewal date. Plans, buying credits, the team, invites, scheduled tasks, and moving a task to another browser now open app.dassi.ai. The Plan, Gift, and Automations pages are gone. **Connections** holds remote access, MCP servers, command line access, website access, and user scripts. **Models** shows ChatGPT and the accounts you connected, with the other providers below. **Skills** is a list that opens one skill at a time, and **Memory** shows **Save** only when there's something to save. Your name shows instead of your email when your Google account provides it. Old links such as `#plan`, `#mcp`, and `#automations` open the page that now holds that setting.

### An Account page on app.dassi.ai

**Account**, in the menu under your email on [app.dassi.ai](https://app.dassi.ai), puts everything about your account in one place, and it works on a phone and without the extension. It shows your credits, plan, and renewal date. You can buy credits in one step, from $10, and bought credits never expire. Team owners can invite and remove members, set monthly limits, and see what each member used this month; members can answer an invitation or leave a team. You can also invite friends with a link and see your browsers and whether each is online.

### Connect apps on app.dassi.ai

Manage MCP servers at app.dassi.ai/apps: pick an app from the list of 30, or add a server by URL, and it's saved to your account. In a browser with Dassi installed, the page also shows each app's connection and starts sign-in there. Settings → **Connections** now shows this browser's connections, with **Sign in** and **Reconnect**, and links to the page.

### MCP servers follow your account

The list of MCP servers is saved to your signed-in account, so every browser signed in to it shows the same servers, and a server works everywhere without re-entering a token. The whole entry is saved, including header values and OAuth client secrets, and Dassi can read them. Sign-ins you complete stay in the browser where you did them. Signed out, there are no MCP servers. A list an earlier version kept in the browser is uploaded once if your account has none. If the account already has a list, a different list kept in the browser is removed without being merged.

Dassi can also add, change, or remove a server when you ask, and it reports each server's connection afterward.

### Plugins retired

Settings → Plugins, plugins that Dassi wrote, and saved API connections are removed. To connect an outside service, add an MCP server in Connections or ask Dassi to add one. On update, installed plugins and saved API connection credentials are deleted from your browser.

### A microphone button for voice typing

Click into a text box on any page and a small microphone button appears in its bottom right corner. Click it, talk, then click stop, and your words are typed where the cursor is, the same as with the shortcut. To hide it, turn off **Microphone button on pages** in **Models → Voice**. See [voice dictation](/guides/voice-dictation/).

### Name your browsers

**Scheduled** on app.dassi.ai lists each browser with a **Rename** button, so a schedule can run on "Work Mac" instead of "macOS · f03c". The browser you're using is marked **This browser**, and the name shows in every browser and on your phone. The message that a running schedule can't be moved now goes away when the run ends.

### Check browser task results in ChatGPT and Claude

When a browser task from ChatGPT or Claude finishes, the result can include what Dassi expected, what it saw, how it checked, and up to three recent screenshots. The preview card in ChatGPT shows the same checks and images, and its progress view disappears when the task ends. Screenshots are available for 15 minutes after the task ends. Preview: a separate connection address now shows a live Dassi card in ChatGPT while a task runs, with progress, **Stop**, and the result. Your existing ChatGPT and Claude connections are unchanged.

### Answer questions without taking over the tab

Dassi no longer shows the browser control notice when it starts answering. It can read ordinary web pages and capture the visible tab without attaching the debugger. The notice and **Stop** button appear when Dassi opens a task tab or connects the debugger.

### Fixes

- A remote task from ChatGPT, Claude, or Telegram that runs out of credits now says so and how to continue, instead of showing a raw server error.
- Slow WhatsApp and Telegram attachments keep downloading past 30 seconds while data is arriving. If the connection stalls, Dassi retries the attachment once before the agent starts.

### A build of Dassi for developers' sandboxes

Developers who run agents in their own containers can run Dassi there with no account, on their own model, with nothing to pay Dassi. The standalone build makes no requests to Dassi's servers. A public [sandbox repository](https://github.com/omnify-labs/dassi-sandbox) holds a Dockerfile and each released version. It's free to use but not open source. The Chrome Web Store extension is unchanged.

---

## v0.116.1

### Talk to Dassi in the web app

Type a task on [app.dassi.ai](https://app.dassi.ai) and the page becomes the conversation: your message, the steps Dassi takes as it takes them, and its reply, with a box underneath to reply or to stop the task. Dassi works in a collapsed tab group of its own, so your current tab is left alone, and **Open in Chrome** brings that tab forward with the side panel. A later message continues the same conversation, including one you started in the side panel. When a step needs your OK, the conversation says so and **Review in Chrome** opens the tab to answer. Suggestions and the Library's **Run** start a conversation on the page too. Scheduled runs can be read but have no reply box. Conversations are text only and stay in the Chrome that ran them. This needs the next extension version; with an earlier one, the web app keeps opening a new tab with the side panel. A task that finished in a tab you left open now shows under Earlier right away.

### See and manage schedules from any device

**Scheduled** on app.dassi.ai now reads your schedules from your account, so it works on a phone and in a browser without the extension. Each schedule shows when it runs next, the result of its latest run, and which browser it's waiting for if that browser is closed. You can pause, resume, delete, or run a schedule on another browser, and the change applies everywhere. Your browsers are listed with whether each is online or when it was last seen. Run now, live steps, and the full run history still need the browser that runs the schedule. See [scheduled tasks](/guides/scheduled-tasks/).

### Schedules live in your account

An automation's schedule now lives in your account instead of in one Chrome, so pausing, editing, or deleting it takes effect at once in every signed-in browser. The agent can also edit an automation that another browser runs. A run missed while Chrome was closed now starts for every kind of schedule, once, when Chrome is next open, up to 24 hours late. Later than that, it's listed as missed. Chrome sometimes drops an extension's alarms; Dassi now recreates them whenever it wakes. Existing automations move over by themselves and keep their time and history. Scheduling needs a signed-in account: signed out, nothing scheduled runs.

---

## v0.116.0

### The web app is one list of your tasks

[app.dassi.ai](https://app.dassi.ai) now has a single navigation rail: **New task**, **Search**, **Scheduled**, and **Library**, then every task in this browser grouped by whether it's waiting for you, running, or earlier. Each task has its own page with its steps and a button that opens its tab in Chrome. **Plan & billing**, **Redeem a code**, and **Sign out** moved into the account menu. Old links from scheduled-run emails and the gallery still work. See the [task dashboard](/guides/task-dashboard/).

### Home suggests what Dassi could do next

The home page now shows a short list of suggestions, each a fact from a page you use with one action. Click the action to start the task. **Turn on suggestions** creates a daily "Home suggestions" scheduled task that reads a summary of your Chrome history, after Chrome's permission prompt. The tiles of scheduled-task replies and **Suggest pages from my history** are gone; tasks you added with it stay as ordinary scheduled tasks. See [suggestions on the home page](/guides/task-dashboard/#suggestions-on-the-home-page).

### Tasks can start in a blank tab

A task that starts in a blank tab now opens its first page there. Before, the first attempt failed and Dassi had to open a second tab.

### Connect ChatGPT and Claude from Dassi

Open the side panel on chatgpt.com or claude.ai, or choose the app in browser setup, and Dassi opens the app's setup form with the server address filled in. You still decide whether to accept warnings, create the connection, and approve access. Manual setup stays available. Browser setup also waits for Chrome to confirm your account after sign-in, so you can sign out and back in from the same tab.

### One look across the extension and the web app

The side panel, settings page, and web app share one interface library, so buttons, menus, and dialogs behave the same everywhere. Replies have a new layout for headings, tables, quotes, checklists, and code. Slash commands, the model picker, and menus work fully from the keyboard. Settings pages are links you can open in a new tab, and saved recordings open from the keyboard. The bug-report window closes with Escape and keeps focus inside. Email sign-in codes can be filled in by your browser or phone in one step.

### Model list changes

The OpenRouter list adds MiniMax M4 and drops GLM-5 Turbo. The GitHub Copilot list drops Gemini 3.8 Flash. Google AI Ultra plan sign-in isn't available in the browser.

---

## v0.115.0

### The web app opens on a home page of what your tasks found

[app.dassi.ai](https://app.dassi.ai) now opens on a home page titled with today's date. It shows one tile for each [scheduled task](/guides/scheduled-tasks/) with its latest answer on the page, so a table of your ten most recent transactions is already there when you arrive. Click a tile's title to open the task beside the page, or its site name to open the site. A line at the top says how many tasks are waiting for you.

The task list moved to its own page. The sidebar now lists **Home**, then the task buckets, then the galleries, with **Plan & billing** and **Redeem a code** at the bottom. See the [task dashboard](/guides/task-dashboard/).

Every page of the web app now matches the side panel: the same warm off-white background, system font, rounded shapes, and a composer with a round send button. Signed out, the web app shows only the sign-in page, and the sidebar appears after you sign in.

### Suggest pages for your home page

Choose **Suggest pages from my history** to see up to six pages you opened on at least five of the last 30 days. Click **Add** on one and Dassi creates a daily 07:00 task that only reads that page, and runs it once right away.

Dassi reads your history only during that click, after Chrome's own permission prompt, and sends the list to the open page and nowhere else. Nothing is stored. Sign-in pages, search results, local addresses, the Dassi web app, and sites that already have a scheduled task are left out, as are pages whose site or title contains a word from a short list (banking, health, adult, dating, gambling). That list is a filter, not a guarantee. Query strings are dropped from addresses, and unread counts and email addresses from titles.

Tiles need a recent extension, and suggestions need the extension release that ships with this version. An older extension opens on the task list as before. A task that another of your browsers runs shows the last short reply your account carries, or says which browser read it.

### The daily background review reads only the last seven days

Once a day Dassi rereads the chats you used and saves reusable steps for those sites. It used to read everything it hadn't reviewed yet, however old. From 0.97.0 to 0.114.3 a bug skipped almost every review, so after updating to 0.114.4 each browser reviewed about eight weeks of chats at once, which used credits on Dassi Pro. Now a chat nobody has used in the last seven days isn't reviewed, and a chat still in use is read from seven days back at most.

### Voice use is counted

Dassi now reports when voice is set up and each time speech is turned into text, so the number of people using voice can be counted. The events carry no audio, transcript, length, or language. See [voice dictation](/guides/voice-dictation/).

---

## v0.114.6

### Messages start faster

Dassi no longer waits on the server before each message. It uses the copy of your skills, memory, and preferences already on the device and refreshes them in the background, so a slow request can't delay or refuse a message (it used to fail with "Could not sync skills" after 15 seconds). Opening the side panel refreshes all three. A change made on another device reaches this one after the next refresh. The first message on a device that has never synced, and typing `/name` for a skill the device doesn't have, still sync first.

Dassi Pro messages also stop waiting for the account check. Only the first Dassi Pro run on a device, per account, waits for it. Billing status is now read once and kept on the device, so the side panel balance and the **Plan** tab in Settings show right away and update when the server answers.

### Faster follow-ups with a local model

With a model on your own computer (LM Studio, Ollama), new chats no longer make the model re-read Dassi's full instructions, and later messages in a long chat no longer make it re-read the whole chat. Dassi sends the tab list again only when your tabs have changed, and a site's instructions only when the site has changed.

### Side panel and Settings open sooner

The side panel no longer waits for remote settings before you can type. Settings appears as soon as it has read your saved sign-in, and it no longer waits for Google Fonts. Text in the monospace font uses your system's monospace font until the web font arrives.

### Add credits in one click

The **Plan** tab's credit card now reads **Add credits**. Choose $10, $20, $50, or $100 to open checkout, and each amount shows the credits it buys. **Other amount** starts empty, and its button names the credits before checkout opens, for example **Add 40,000 credits**. This replaces a bare dollar box where typing 400 meant $400, not 400 credits.

---

## v0.114.5

### Dassi Lite answers again on pages

Dassi Lite had stopped answering whenever a message included a screenshot, which is every message sent from a web page. Lite now tries several free routes until one answers. If none will take the screenshot, Dassi drops it and adds a short note in its place. Lite's first reply can take a few seconds longer while it finds a route that works, and each new conversation tries screenshots again first.

### Voice setup works when Hugging Face is unreachable

If a voice download fails or stalls, Dassi now switches to a mirror and keeps the parts it already has. You can also choose **Import files…** in the setup window to install the model files from disk, for example from another computer. Dassi checks each file before using it. See [voice dictation](/guides/voice-dictation/#troubleshooting).

Voice settings and the setup window now follow your Dassi language, and setup shows how much space you need.

### Voice typing shows when it's getting ready

After you press the voice typing shortcut, the pill appears right away and says **Getting ready…** until the microphone is live. Start talking when the level meter appears, so the first words aren't lost.

### Fewer false "Permission Required" cards

The side panel no longer shows **Permission Required** for slow web requests when Dassi already has access to the site. The card now appears only when site access was restricted in `chrome://extensions`.

### Lower memory use with long chat histories

Dassi's daily review of past conversations no longer loads every chat. When suggestions are off, pages also skip loading the suggestions widget. If you turn suggestions on, reload any open pages where you want to see it.

---

## v0.114.2

### Messages no longer get stuck after the panel sits idle

If you left the side panel open for a while and then sent a message, it could stay on screen with no reply. Dassi now reconnects when the background worker has gone idle, so the message goes through.

---

## v0.114.0

### Type with your voice in any text box

Click into a text box on any web page, press **Option+Shift+Space** on Mac or **Alt+Shift+Space** on Windows and Linux, and talk. Press the shortcut again, and Dassi types what you said where your cursor is. It also copies the text to your clipboard, so you can paste it if a page doesn't take it.

![An example reply form on a web page with the Dassi voice pill at the bottom, showing a level meter, a timer, the shortcut to stop, and a stop button](/images/voice-dictation/voice-typing.png)

Dassi turns your speech into text on your own computer, so your audio is never uploaded. Voice is included in every plan and needs a one-time setup. [See the voice dictation guide](/guides/voice-dictation/#type-with-your-voice-in-any-text-box)

---

## v0.107.2

### Tasks & rewards from the toolbar gift

A gift icon in the toolbar opens **Tasks & rewards**, a single place to earn extra credits. It lists the **Invite friends** card, which explains how referral credits work, and a **Starter task** section for sharing a use case.

The starter task asks you to share what you used Dassi for. Write a short description, then post it to X or to r/dassi_ai, or copy the text and paste it into another platform. After you publish, email a screenshot of your post and your Dassi account email to the address shown in the dialog. Dassi reviews it and adds credits if it's approved, with one reward per platform. Credits aren't added automatically.

The starter task only appears for people in India. Everyone else sees the invite card.

---

## v0.107.0

### Signup credits now reflect your region

The free credits shown on the sign-in screen now come from the server, so the amount matches what your account actually gets. In India, new accounts get a different amount from the default, and the sign-in screen shows that number from the start rather than briefly showing a different one.

### Earn credits by sharing a use case (India)

Free accounts in India now see a card that offers credits for sharing a use case, in **Settings → Plan** and in the low-credits prompt in the side panel. Click **Share a use case**, describe a task you tried, then post it to X or to r/dassi, or copy the text to use in another app. Email a screenshot of your published post, along with your Dassi account email, to the support address shown on the card. If the post is approved, Dassi adds the credits and replies by email.

Disclose the reward in your post (the draft includes a disclosure line), and on X turn on Paid Partnership. Each account can earn this reward once. The card disappears once you have a paid plan or have bought credits.

---

## v0.103.9

### One sidebar per browser window

The sidebar now stays open as you switch tabs. Opening or switching tabs keeps the same sidebar and the same selected task, and closing it keeps it closed until you open it again from the toolbar icon. Each browser window keeps its own task and open or closed state.

New task groups stay in the window of the tab they started from, instead of Chrome moving a background-window tab into the window you're focused on. Questions about the page you're viewing follow your current tab without changing which task owns the conversation, and voice dictation continues the current window's conversation.

### Sign-in keeps your first message

If you send a message or attach a page before signing in, it's saved through sign-in and the extension reload, then sent once you're connected. Canceling removes it, and logging out or switching accounts never carries it over.

### See every eligible plan in one row

Plan & Billing shows all eligible personal plans in one horizontally scrolling row, so **See all plans** and **Show fewer plans** are gone. Quick upgrade now offers the same plans as Plan & Billing for your region. [See Plans & Billing](/reference/plans-and-billing/)

### History errors are recoverable

If conversation history can't be read, Dassi now shows a retry action instead of an empty list. Bug reports also include a small storage health log (IDs, timestamps, and error types only, never conversation text) to help diagnose these problems.

---

## v0.103.5

### A new welcome page after you install

Installing Dassi now opens a welcome page at [app.dassi.ai](https://app.dassi.ai). If you're signed out, you sign in right on the page with Google or an email code, and then the getting-started guide appears in your workspace.

The guide walks you through setup with screenshots of the real side panel, including how to pin the extension. It keeps its progress in sync with the extension, so steps check off as you finish them. You don't have to finish setup first: the starter tasks are available right away, and you can skip to your workspace whenever you like.

One starter task reads the top stories on Hacker News and saves a brief to Google Docs. Dassi opens a tab and the side panel for you and starts the task. If it can't, the page shows an error you can retry instead of marking the step done. Older `/installed` links still land on the same page.

---

## v0.101.2

### Clearer plan picker and Legacy badge

The plan picker in Settings is now headed **Pricing plans**. If you're on a plan with your original billing terms, a **Legacy** badge now appears beside the plan name. Your current price and credits are kept while you stay on that plan. Switching plans or billing periods uses current pricing and replaces your legacy allowance.

---

## v0.99.2

### One account across the website, app, and extension

The app now has a shared account menu in the top-right corner, with a single sign-in dialog. Your plan and publishing use the same website account, so signing in once covers all three. Signing out in one place signs you out everywhere. Existing app sessions carry over, so you won't need to sign in again after updating.

### Buy plans from the app

[app.dassi.ai/plan](https://app.dassi.ai/plan) lets you compare personal and Team plans without installing the extension or signing in. When you're ready, pay or manage your subscription in Stripe and you'll return to the same page.

### Plan availability follows your country

Whether you can buy Lite, Starter, Pro, or Max now depends on the country you're buying from, not on your interface language. If your language is set to Chinese and you're outside China, you can buy managed plans. Lite can also be bought in Chinese yuan. [See Plans & Billing](/reference/plans-and-billing/)

### Buy Lite once, and see how you'll pay

Where one-time purchases are available (India today), the Lite card has **Buy once · 30 days**. It gives you 30 days of Lite with no renewal, and you can buy again to extend. The **Buy once** button now shows your payment method: UPI in India, WeChat Pay and Alipay in China. One-time checkout also says plainly that it won't renew.

If you hold a one-time plan, subscriptions below it are disabled until it ends, with a note saying when they become available.

### Inactive teams stay out of your personal billing

In **Plan & Billing**, your personal plan now comes first. A team with no current subscription shows as a compact **Inactive team** card with an optional **Set up billing** button. Members, pending invitations, and past usage stay manageable.

### Tasks keep running when you close the side panel

Closing the side panel no longer interrupts a task. Reopen it to see the same progress or the finished result. **Stop** and closing the task's tab group still cancel it. If you close the last tab in the group, the task stops and History explains why.

### Live status card in the conversation

A compact card now shows what the current task is doing or waiting for. Open **Details** to see active tasks and finished steps, or click **Stop** to interrupt. The card replaces the separate running activity feed. The branch selector, **Continue from here**, and **Fresh context** controls are gone; your stored history is unchanged.

### Smaller improvements

- The toolbar's gift icon is now a labeled **Invite** button. Its tooltip shows the referral reward.
- Chrome's `Failed to fetch` model errors now retry automatically instead of ending the task. Completed tool results are kept, and **Stop** cancels the wait.
- When Chrome blocks dragging a local file onto a page, Dassi explains the restriction and suggests a file-input upload instead.
- Configured MCP servers can now list and read resources.
- The out-of-credit notice shows the next plan up with its price in your billing currency.
- The CLI can save a local HTML and JSON report of a delegated task with `result <task-id> --output-dir <folder>` or `run --wait <duration> --output-dir <folder>`. Reports include the answer, conversation, tool calls, screenshots, and generated files.

---

## v0.97.0

### Guided setup for connecting an AI app to your Chrome

The `/connect` page on dassi.ai now walks you through connecting an AI app, such as ChatGPT or Claude, to the Chrome where Dassi is installed. The same guided steps appear when an app asks for permission to use your browser.

The page signs your Dassi extension in with the account you're already using on the site, sets up Dassi's managed models if your account has them, and then asks you to turn on browser access. You approve the app yourself with a click, and nothing is enabled behind your back. If you already chose an account or a model provider in the extension, setup keeps your choices. If you open the page before installing Dassi, it picks up where you left off as soon as the extension is installed.

Setup ends with a quick check: the AI app asks your browser to read a short code from a page, and the setup page confirms it came back. That way you know the whole path works, not just the first step.

On a phone, setup can email you the setup link at your verified address, so you can finish on a computer that's connected. You can also see the status of a task and cancel it from the page.

Tasks only start when your browser has checked in recently, so a closed or sleeping Chrome shows up as disconnected instead of silently hanging. A task that your browser doesn't pick up in time expires. Retrying a request won't create a duplicate task.

---

## v0.93.2

### Clearer message when a free trial isn't available

Each device gets one free trial. If you sign in to a new account on a device that already used its trial, Dassi now says so in the side panel instead of showing a generic credit or paywall error. The notice has **Switch account** (to sign back in to the account you used before and reach any remaining credits), **View plans**, and **Contact support** if you think it's a mistake. The **Plan** tab in Settings also marks the trial as unavailable.

---

## v0.77.0

### A new Lite plan for eligible accounts

Some accounts now see **Lite**, a lower-priced plan with managed credits included — no API key needed. It's offered automatically to accounts Dassi detects as eligible based on location. If your account qualifies, you'll see it next to Starter and Pro under the **Monthly** toggle in **Settings → Plan**.

### Upgrade prompts go straight to the right checkout

Hitting an upgrade prompt inside Dassi now opens checkout for the plan that actually fits your account instead of a generic plans page: your own billing management if you're already subscribed, Developer checkout if you're using your own API key, and otherwise Lite or Starter checkout depending on eligibility. The "bring your own key" plan is now labeled **Developer** throughout Dassi, rather than BYOK.

### Didn't finish checkout? You'll get a reminder

If you start checkout and don't complete payment, Dassi now emails your account's verified address a little later with a link to pick up where you left off, from any device. You'll get at most one reminder a day, and none if you've already subscribed another way or unsubscribed from checkout reminders.

---

## v0.39.0

### Task dashboard at app.dassi.ai

A new web page, [app.dassi.ai](https://app.dassi.ai), shows every dassi task across your browser in one place — what's running, what needs your approval, what's scheduled, and what's recently finished. Type a prompt into its command bar to start a new task without opening a tab first. [Learn more](/guides/task-dashboard/)

### Custom endpoints: no API key required, plus adjustable timeout

The **Custom (OpenAI-compatible)** connection card no longer requires an API key — servers that don't need auth, like LM Studio, Ollama, and vLLM, can leave the field blank. Plain HTTP base URLs are now accepted for any host, not just `localhost`, so self-hosted servers elsewhere on your LAN connect too.

A new **Advanced** section lets you set how long dassi waits for the model to start responding (10–600 seconds, default 600) — useful for large local models with a slow first token. If a request fails right after a successful connection, dassi now shows a specific message pointing at the server's CORS settings instead of a generic network error. [Learn more](/guides/connect-ai-provider/#custom-openai-compatible-endpoint)

### Auto-approve sessions no longer expire

Choosing **Approve + auto-approve rest of session** on a plan used to stop auto-approving after 20 plans or 30 minutes, whichever came first. It now stays active for the whole conversation until you click **Stop**.

---

## v0.35.0

### Pay with WeChat

If your Dassi interface language is set to Chinese, plan cards in **Settings → Plan & Billing** now show a **微信支付** (WeChat Pay) button. This lets you buy any tier — BYOK, Starter, Pro, or Max — as a one-time payment without signing up for a recurring subscription.

The term matches the billing interval toggle: 30 days at the monthly price, or 365 days at the annual price. Prices are in USD; Stripe shows the ¥ equivalent at checkout. The purchase doesn't auto-renew — when the term ends, access expires automatically.

The WeChat Pay button only appears when you have no active subscription. [See Plans & Billing](/reference/plans-and-billing/)

### Bug fix: monthly credits on annual plans

Annual managed subscribers (Starter, Pro, and Max) were only receiving their tier's credit allowance once per year — when the annual invoice was paid — rather than monthly. This is now fixed. If you're on an annual plan, your credit refreshes every month throughout the year.

---

## v0.34.1

### Annual pricing in the Plans tab

The **Plans & Billing** tab now defaults to the yearly billing view and shows annual prices as a per-month-billed-annually figure — so a plan billed at $120/year displays as $10/month. Use the **Monthly / Yearly** toggle to compare both intervals side by side. Choosing annual billing saves up to 50% across all plans.

The button on each plan card now reads "Get Starter", "Get Pro", and so on, so it's clear which tier you're selecting before you commit.

[See Plans & Billing](/reference/plans-and-billing/)

### Model picker now scrolls

The model dropdown in the sidebar now scrolls when there are more models than fit on screen. This was most noticeable when several AI providers were connected at the same time.

### CLI: multiple Chrome profiles

If you use the Dassi CLI with more than one Chrome profile open, each profile now registers with the CLI daemon using a stable install ID and an optional label. This lets CLI commands reliably target the right browser when multiple profiles are running.

### Bug fixes

- Model picker dropdown overflowed the panel when many providers were connected. It now scrolls.

---

## v0.34.0

### Scheduled tasks

You can now set up recurring daily tasks that Dassi runs automatically. Ask Dassi in the side panel with a time, a site, and what to do — Dassi shows a consent card, and once you approve, the task runs every day at that time, even when the side panel is closed, as long as Chrome is open. [Learn more](/guides/scheduled-tasks/)

Manage all your schedules from the **Schedules** tab in Options — pause, resume, or delete tasks at any time.

### Gmail integration

When you're on Gmail, Dassi can now send email through Gmail's own message pipeline instead of clicking through the compose UI. Messages land correctly in your Sent folder and support `to`, `cc`, `bcc`, subjects, and plain-text or HTML bodies. [Learn more](/guides/browser-automation/#gmail)

### Bug fixes

- **Scheduled tasks now fail independently.** Previously, a single recurring task that failed repeatedly could affect all tasks in the session. Now each task tracks failures on its own — after three consecutive failures, only that task is paused. It stays visible in the **Schedules** tab and can be resumed once the underlying problem is fixed.

---

## v0.33.0

### Automate WhatsApp Web

Dassi now works with WhatsApp Web. Open [web.whatsapp.com](https://web.whatsapp.com) in a tab and Dassi automatically gains 12 tools for reading messages, sending text and files, reacting, searching chats, and managing group members. Every write action asks for your confirmation before it runs. [Learn more](/guides/whatsapp/)

<!-- TODO: screenshot of WhatsApp tools in action -->

### Connect to Azure, Ollama, or any OpenAI-compatible endpoint

You can now point Dassi at any server that speaks the OpenAI Chat Completions API — Azure OpenAI, LiteLLM, Ollama, vLLM, or any self-hosted inference proxy. Enter a base URL, model ID, and API key in the **Custom (OpenAI-compatible)** card in **Settings → Connection**. [Learn more](/guides/connect-ai-provider/#custom-openai-compatible-endpoint)

### New default model: Gemini 3.5 Flash

Managed accounts now default to **Gemini 3.5 Flash**, which is faster and more cost-efficient than the previous default. You can switch to any other available model in **Settings** at any time.

### Updates apply automatically

When Chrome downloads a new version of Dassi, it now applies the update in the background without waiting for a browser restart — as long as no task is running and the sidebar isn't open.

### Token and cost tracking with /usage

Type `/usage` in the message composer to see a breakdown of how many tokens the current task and the full session have used, along with the estimated API cost.

### Bug fixes and improvements

- WebMCP tools now surface the full underlying error message when something goes wrong on the page, instead of a generic failure notice.

---

## v0.32.2

### Monthly/Yearly toggle on the Plan tab

The Plan & Billing tab now shows all four plans — BYOK, Starter, Pro, and Max — side by side in a single flat grid. A **Monthly** / **Yearly** toggle above the cards lets you compare prices at both billing intervals without leaving the tab.

Switch to **Yearly** to see the discounted annual price for each plan, with the equivalent monthly cost struck through and a "Save X%" badge so the difference is obvious at a glance. BYOK yearly is $60/year (50% off the monthly rate); managed plans (Starter, Pro, Max) save approximately 17%.

Your current plan appears in the **Current Plan** row at the top. Click **Manage** on that row to switch plans, update payment, or cancel through the Stripe billing portal.

<!-- TODO: screenshot of the new flat tier picker with Yearly selected -->

---

## v0.32.1

### Free credit for new users

New accounts now get $5 in free managed credits to get started — no credit card. Use it to try Dassi before committing to a paid plan.

When you install Dassi, the welcome screen shows the offer. Sign in to claim it.

See [Plans & Billing](/reference/plans-and-billing/) for details on what managed credits cover.

<!-- TODO: screenshot of welcome modal -->

### Bug fixes

- Signing in or out from the options page (or an OAuth popup) now immediately updates the sidebar panel, without needing to close and reopen it.
- New accounts are no longer incorrectly blocked by a paywall before Dassi finishes setting up the account.

---

## v0.32.0

### Start fresh in Telegram with /new

If you use Dassi through the Telegram bot, you can now send `/new` to instantly clear your conversation and start a fresh session. Dassi stops any task that's currently running right away — `/new` doesn't wait in line behind ongoing work. If you sent a message and then quickly sent `/new` before Dassi had a chance to respond, the earlier message is automatically cancelled so you're not left with a stale reply.

### More accurate browser automation

Dassi now detects when a JavaScript selector it uses to find an element on the page matches more than one element. When that happens, Dassi sees which elements were matched and which one it acted on, and can course-correct on the spot by using a more specific approach. This reduces cases where Dassi clicked the wrong button on pages with multiple similar elements — for example, hitting "Send feedback" instead of "Send" on Gmail.

### Bug fixes

- **Telegram: long tasks no longer cut short.** Tasks that took several minutes via Telegram were sometimes killed by the gateway watchdog because acknowledgement and liveness checks were treated as the same signal. They're now separate, so long research or multi-step tasks complete reliably.
- **Telegram: replies no longer lost after Chrome restarts.** If Chrome (or the extension's service worker) restarted while Dassi was mid-task, the completed reply sometimes never reached the Telegram bot. Dassi now flushes any unsent replies when it starts up and when you open the sidebar.

---

## v0.31.1

### More reliable JavaScript actions

When Dassi uses JavaScript to click a button, submit a form, or dispatch a UI event, it now checks whether the action actually had an effect. If the page URL and title both stayed the same after a state-changing script ran — a strong sign the click missed its target or the event was rejected — Dassi flags the result as unconfirmed and investigates further instead of reporting success. This eliminates a class of false "I did it" responses, most notably on single-page apps where a failed submit returns no error.

### Dead-link and redirect detection

Dassi now verifies every URL it visits resolves to a live page. It detects soft 404s, robot-check pages, and silent redirects (where a URL appears to succeed but lands on a homepage or generic search page). When Dassi finds a dead or redirected URL it won't cite that address as a valid result — it'll tell you what happened and try a different approach.

### Gemini 3.5 Flash available via Google BYOK

If you've connected your own Google AI Studio API key, Gemini 3.5 Flash is now available as a model option. See [AI Models & Providers](/guides/connect-ai-provider/) for setup details.

### Title-change trigger for scheduled tasks

Scheduled tasks can now use a `"title"` trigger in addition to the default timer. A title-triggered task wakes up whenever the watched tab's page title changes — no polling interval required. This is ideal for monitoring inboxes, chat apps, and dashboards that reflect new activity in their title (for example, "(28) WhatsApp Web" or "Inbox (12) – Gmail"). The trigger mutes itself while Dassi is working and briefly after, so Dassi's own activity can't accidentally re-trigger the task.

### Smarter tool routing on WebMCP pages

On web pages that expose [WebMCP](https://github.com/google-deepmind/model-context-protocol) tools, Dassi now preferentially calls those page-native tools instead of DOM scraping. Page-declared tools return canonical IDs and confirmed state rather than scraped values, so automation on WebMCP-enabled apps is more reliable.

### Telegram: typing indicator

The Telegram integration now shows a "typing…" indicator while Dassi is processing your request, giving you visual feedback right away.

### Bug fixes

- Fixed `fetch_url` incorrectly sending a request body on GET and HEAD requests, which caused some servers to reject the call.

---

## v0.31.0

### Four new BYOK providers: Groq, Cerebras, HuggingFace, and Mistral

You can now bring your own API key for four more providers — Groq, Cerebras, HuggingFace, and Mistral — alongside the existing lineup of OpenAI, Google, Anthropic, DeepSeek, OpenRouter, Kimi, and xAI. Each new provider shows up as its own card in **Settings → Connections**. Add your key, pick a model, and Dassi routes your tasks through it.

[See all supported BYOK providers](/guides/connect-ai-provider/#bring-your-own-key-byok)

### Telegram voice notes

If you use Dassi through Telegram, you can now send a voice note instead of typing. Dassi transcribes it using Whisper and treats the text as your prompt. You'll need a BYOK key for either OpenAI or Groq, and you pick which one handles transcription in **Settings → Preferences → Voice transcription**.

[Set up voice transcription](/guides/connect-ai-provider/)

### Import skill bundles from .zip files

The **Import Skill** dialog now accepts `.zip` bundles in addition to a SKILL.md URL. A bundle is a folder containing `SKILL.md` at the root, plus optional `references/` and `assets/` subdirectories, zipped together. Drop the file in and Dassi installs the skill along with all its included text files.

[Import a skill bundle](/guides/skills-and-context/#importing-a-skill-bundle)

### German language support

The Dassi interface is now available in German. Switch the language in **Settings → Preferences**.

### Contact tab in Settings

A new **Contact** tab in Settings gives you quick access to the support email, Discord, and Reddit community — without leaving your browser.

### Bug fixes

- Adding a BYOK key while on a free trial no longer clears your remaining free-tier credits.
- The notification gateway now automatically recovers a stale push endpoint when the service worker wakes — this fixes occasional missed Telegram notifications.
- Signing in from the Settings page now triggers proper account provisioning.

---

## v0.30.0

### Cross-tab image capture

dassi can now pick up an image from one web page and use it as an attachment on another — without any manual downloading. For example, it can copy a product photo from a catalog and attach it to an upload field on a different site.

Captured images respect the source page's login session, so photos behind authentication work the same as public ones. [Learn more](/guides/browser-automation/#screenshots)

### Telegram reaction feedback

When you send dassi a task via Telegram, your message now gets a 👀 reaction as soon as dassi picks it up. You'll see ✅ when the task completes and ❌ if something goes wrong — so you always know the state of your request without waiting for a reply.

### More reliable handling of long tasks and large pages

Two under-the-hood improvements make extended tasks more consistent:

- **Screenshot memory** — screenshots dassi takes during a session are now stored locally. If a long task triggers context compression, dassi can still retrieve and reason about earlier screenshots rather than losing them.
- **Large content handling** — when a page produces a very large amount of text (search results, documentation, data exports), dassi now saves it to local storage and reads it in chunks instead of loading everything into context at once. This prevents context overload on content-heavy pages.

---

## v0.29.0

### Persistent site tools

dassi can now install lightweight JavaScript tools directly on specific websites that persist across sessions. Once installed, dassi calls them automatically on matching pages without re-injecting code each time. You can view and delete installed tools in **Settings > User Scripts**. [Learn more](/guides/user-scripts/)

### More models on OpenRouter

The OpenRouter provider now includes Qwen 3 (vision and text-only reasoning variants), Z.ai GLM (vision and text-only), and MiniMax M2.7, alongside the existing GPT-5.5, Grok 4, Kimi K2.6, and Llama 4 Scout. [See the full model list](/guides/connect-ai-provider/)

### Vision capability warning

When you select a text-only model (one that can't analyze screenshots), dassi now shows a **⚠ No vision** badge next to the model name and a persistent reminder below the chat input. Models without vision still work well for writing, coding, and reasoning tasks. [Learn more](/guides/connect-ai-provider/)

### Improved subscription management

The **Manage** button on the Current Plan card now opens a dropdown with separate **Switch plan** and **Cancel subscription** options. [Learn more](/reference/plans-and-billing/#managing-your-subscription)

### BYOK on managed plans

Starter, Pro, and Max subscribers can now connect their own API keys (BYOK) in addition to using managed credits.

### Richer skill details

The skill detail view in **Settings > Skills** now shows each skill's token footprint (always-loaded tokens vs. on-activation tokens), any tool restrictions, and custom metadata from the skill's specification. [Learn more](/guides/skills-and-context/#managing-skills)

---

## v0.28.0

### AI-generated user scripts

Dassi can now write and manage persistent JavaScript snippets — called user scripts — that run automatically on every future visit to matching sites. Tell Dassi what you want in chat ("highlight all TODO comments on our wiki", "pre-fill this form field"), and it creates, registers, and manages the script for you.

A confirmation card appears in the chat after each script is created, with an **Undo** button so you can remove a script immediately if you change your mind.

The first time you ask Dassi to create a script, a setup card walks you through two one-time Chrome permissions. [Learn more](/guides/user-scripts/)

<!-- TODO: screenshot of user script confirmation card -->

### More providers for BYOK

Bring your own API key from four new providers:

- **DeepSeek** — DeepSeek V4 Pro and V4 Flash
- **OpenRouter** — routes to GPT, Grok, Kimi, Qwen, and more via a single key
- **Kimi (Moonshot AI)** — Kimi K2.6 and K2.5
- **xAI (Grok)** — Grok 4.3, Grok 4 Fast, and Grok 4 Fast (1M context)

Provider configuration is now in the **Plan** tab (the **BYOK** section), replacing the separate Connection tab. [Learn more](/guides/connect-ai-provider/)

### Model refresh

The BYOK model lineup is updated: OpenAI adds **GPT-5.5**, Anthropic adds **Claude Opus 4.7**, and Google's **Gemini 3.1 Flash Lite** is now generally available.

### Welcome screen on fresh install

A welcome modal appears the first time you open Dassi after installing it, pointing you to key features including Remote control.

### Remote control reliability

The Telegram push subscription layer now automatically detects and repairs drift, so Remote control sessions stay connected more reliably after long idle periods.

---

## v0.27.0

### Control Dassi from Telegram

You can now send tasks to Dassi from your phone via Telegram and get replies without touching your computer. Link your Telegram account in **Settings → Gateway**, then message `@dassi_ai_bot` with whatever you want done. Dassi runs the task in Chrome and replies when it's finished — attachments and photos work too.

The same conversation appears in Dassi's side panel, so you can watch tasks run live or review them later. If you have Dassi on multiple computers, you can link them all and use `/use <label>` to choose which one handles requests. [Learn more](/guides/telegram-remote-control/)

---

## v0.26.3

### File references

You can now give Dassi persistent access to files and folders on your computer. Add references in **Settings → References**, then pin the ones you want to share for a given conversation. Dassi can browse directories, read documents and code files, and write new files inside any pinned reference — so you can ask it to, say, read a folder of invoices or write a script to your project directory. [Learn more](/guides/file-references/)

### Background task status bar

When scheduled background tasks are active, a status bar now appears at the top of the chat. Each task shows a preview of its instruction, how often it runs, and a **Stop** button. A green dot means the task is running normally; a red dot means it stopped due to an error.

If Dassi exhausts your AI budget while running background tasks, it automatically cancels all scheduled tasks for that session, shows a red **!** badge on the extension icon, and sends a desktop notification.

### Settings tab order

The **Plan** tab now appears first in the settings navigation, and the BYOK pricing section is the default view within it.

### Bug fix

The `/compact` command now correctly reloads the agent's working context after compressing conversation history, so subsequent messages reflect the compacted summary.

---

## v0.26.2

### Refreshed provider icons in Connection settings

The **Connection** settings tab now shows each AI provider's official logo — the ChatGPT mark for OpenAI, Claude's logo for Anthropic, and Gemini's gradient icon for Google — alongside each provider's full product name. It's much easier to tell at a glance which provider you're connecting or have already connected. [Learn more](/guides/connect-ai-provider/)

<!-- TODO: screenshot of the Connection tab with the three provider cards -->

### Enter key works correctly in rich text editors

Dassi now handles Enter correctly when typing into rich text editors like Gmail compose, Slack, and LinkedIn messaging. Previously, Enter in these editors would insert a raw line break instead of triggering the editor's own Enter handler, which could cause unexpected behavior when submitting messages or creating paragraph breaks. The fix applies automatically — no settings change needed.

---

## v0.26.1

### Sign in with Google for free Gemini access

You can now connect your Google account to use Gemini models through Google's Cloud Code Assist free tier — no subscription or API key required. In **Settings → Connection**, find the Google row and click **Sign In**. Dassi opens Google's login page, you grant access, and Dassi automatically provisions a Cloud Code Assist project. [Learn more](/guides/connect-ai-provider/)

<!-- TODO: screenshot of Google sign-in button in Connection tab -->

### Clearer plan page

Your active plan is now easier to spot: the button on your current tier turns a deeper orange and reads **Current**, replacing the small badge that used to sit at the top of the card. The **RECOMMENDED** badge stays visible on its card at all times, even when you've selected a different tier, so you can always see which plan Dassi suggests.

### Bug fixes

- The Google sign-in button on the settings overlay now shows Google's official brand mark.

---

## v0.26.0

### Redesigned Plan & Billing tab

The **Settings > Plan** tab now has dedicated sections for **Managed Plans** and **BYOK**, so you can browse and subscribe to each independently. A **Current Plan** card at the top shows all active subscriptions at a glance. Each active subscription has its own **Manage** button that opens the Stripe billing portal scoped to just that subscription. [Learn more](/reference/plans-and-billing/)

### BYOK and Managed plans can now run together

You can now subscribe to both a BYOK plan and a Managed plan at the same time. The Current Plan card shows both, and managing one subscription doesn't affect the other. [Learn more](/reference/plans-and-billing/)

### BYOK annual billing

BYOK is now available as an annual subscription for $12/year — a 90% saving compared to the monthly rate. The BYOK section shows both Monthly and Annual cards so you can pick the interval that works for you.

### Starter repriced to $25/month

The Starter managed plan dropped from $30/month to $25/month. Everything included in Starter stays the same.

### Bug fixes

- The dassi sidebar now reliably refreshes state from the correct storage area, fixing edge cases where plan or provider changes weren't reflected until the extension reloaded.

---

## v0.24.1

### Save on BYOK with annual billing

The BYOK plan card in **Settings > Plan** now has a **Monthly / Annual** toggle. Annual billing costs $12 per year — a 90% saving compared to paying $10 month-to-month. Switch the toggle before you subscribe to pick the interval that works for you.

The Plan & Billing settings page is also reorganized into two clear sections — **BYOK Plans** (bring your own API key) and **Managed Plans** (credits included) — so it's easier to compare your options at a glance.

### Your account now lives in the settings header

Your name and profile picture appear in the top-right corner of the Settings page header, alongside a sign-out button. There's no longer a separate Account tab.

### Rate dassi from the sidebar

Open the sidebar overflow menu (**⋮**) and select **Rate dassi** to leave a review on the Chrome Web Store.

### Bug fixes and reliability

- Completing a subscription checkout now automatically dismisses the paywall prompt in the chat panel — no manual reload needed.
- Tasks that stop responding mid-run now auto-recover instead of staying stuck indefinitely.
- Subscription status refreshes each time you open the sidebar and after each task completes, so plan changes take effect without a manual reload.

---

## v0.24.0

### Slash command menu for skills and commands

Type `/` in the message box to open a floating menu listing all your installed skills and built-in commands. Start typing to filter the list, use ↑↓ to navigate, then press Enter or Tab to run. Press Escape to dismiss without running anything.

[Learn more about running skills](/guides/skills-and-context/#running-a-skill)

### Dassi automatically applies relevant skills

When you have skills installed, dassi now recognizes when one applies to your request and uses it without you having to explicitly ask. You can still invoke skills by name or through the slash command menu.

[Learn more about skills](/guides/skills-and-context/)

### Smarter response formatting

Dassi adapts how it presents information based on your task: shopping and recommendation requests surface images and direct links, comparison questions use tables, drafting tasks offer multiple variations, and multi-step workflows show progress summaries.

### BYOK subscription required for API key providers

Using your own OpenAI, Anthropic, or Google AI key now requires an active BYOK plan. A new annual option ($12/yr) is available alongside the monthly plan ($10/mo).

If you're on a BYOK provider without an active subscription, a banner appears in the chat with options to subscribe or switch to free managed credits.

[See plans](/reference/plans-and-billing/)

### Bug fixes

- Dassi no longer asks you to log in before navigating to authenticated services like Gmail, GitHub, or Google Search Console. It goes directly to the page and only surfaces an auth issue if it actually hits a login wall.

---

## v0.23.1

### Bug fixes

- Desktop notifications now consistently show "Agent completed the task" as the message body. Previously the body sometimes repeated the app name instead. The task name (tab group title) is still appended as context when available.

---

## v0.23.0

### Conversation history

You can now browse and restore past conversations. Click the **clock icon** in the sidebar toolbar to see a list of previous sessions, each with an auto-generated title and timestamp. Click any entry to pick up where you left off. [Learn more](/guides/using-the-sidebar/#conversation-history)

<!-- TODO: screenshot of history browser -->

### Live activity feed

A new activity feed appears in the sidebar while dassi is working. It shows a rolling, timestamped log of each action — navigating to a site, reading a page, clicking a button, and more — so you always know what's happening. [Learn more](/guides/using-the-sidebar/#activity-feed)

<!-- TODO: screenshot of activity feed -->

### Switch away while dassi works

When a task takes longer than about 10 seconds, a banner appears offering to let you browse freely while dassi finishes. Click **Switch Away** to jump to another tab. You'll get a desktop notification when the task is complete. [Learn more](/guides/using-the-sidebar/#switch-away-while-dassi-works)

### Automatic tab cleanup

After completing a task, dassi now closes intermediate tabs it opened during research (like search results and reference pages), keeping only the tabs with your final results. [Learn more](/guides/browser-automation/#automatic-tab-cleanup)

### Smarter desktop notifications

Desktop notifications now include the name of your task (shown as the tab group title) so you can tell which task just finished — especially useful when running multiple tasks at once.

### Bug fixes

- Restoring a past conversation no longer causes the original session to disappear from history.
- The "Switch Away" banner no longer appears immediately at the start of subsequent tasks.
- Error and budget-limit screens now properly reset the activity feed.
- Reconnecting after a Chrome restart preserves your active conversation instead of starting a blank session.
