---
title: Task Dashboard
description: See every dassi task across your browser and start new ones from app.dassi.ai.
---

The task dashboard at [app.dassi.ai](https://app.dassi.ai) is a web page that shows every task dassi is running, waiting on, or scheduled to run — across your whole browser, not just the tab you're looking at.

## Why use it

If you've asked dassi to do a few things at once — a task running quietly in a background tab, a plan waiting for your approval, a scheduled task due tomorrow morning — the dashboard puts all of it in one list instead of you hunting through tab groups to find what needs attention.

## Opening the dashboard

Visit [app.dassi.ai](https://app.dassi.ai) in any tab. It connects to the dassi extension running in the same browser automatically — there's nothing to sign in to or configure separately.

If dassi isn't installed, or is installed but disabled, the dashboard shows install steps and an **Add dassi to Chrome** button instead of your task list. After installing, click **I've installed it — reload**.

<!-- TODO: screenshot of task dashboard -->

## The navigation rail

The left rail works like a chat app. At the top are **New task**, **Search**, **Scheduled**, and **Library**. Below them, every task in this browser is listed under its state: waiting for you, running, or earlier. Your account sits at the foot. **Plan & billing**, **Redeem a code**, the ChatGPT and Claude setup, and **Sign out** are in the account menu.

- **Scheduled** lists the tasks that run on a [schedule](/guides/scheduled-tasks/).
- **Library** has three tabs: tasks you saved to run on demand, the ready-made catalog, and guides and publishing.

Select a task to open its own page. It shows where the task stands and the steps Dassi took, and its **Open in Chrome** button focuses the tab and opens the side panel. A task that stopped for your OK says so at the top. The address carries the task (`?task=`), so Back, Forward, and reload keep your place. A past task shows when it was last active, not how it ended.

## Suggestions on the home page

The home page opens on a greeting and the task box. Under it, a short list of things Dassi could do for you. Each one states a fact from a page you use, links to that page, and offers one action. Click the action to start a task made of that action, the fact, and the page's address. Hover a fact for detail, or click × to remove a suggestion.

Select **Turn on suggestions** to create a scheduled task named "Home suggestions" that runs daily at 07:00 and once right away. It appears with your other scheduled tasks, where you can pause, run, or delete it. **Manage** on Home opens it, and **Refresh** runs it again.

Each run gets a summary of your Chrome history: up to ten pages opened on five or more of the last 30 days, and up to 30 opened in the last three days. It includes titles and addresses only, and it goes to the model that runs the task. Chrome asks for history permission first, and without the suggestions task nothing reads your history. Sign-in pages, search results, local addresses, Dassi's own pages, and sites or titles with banking, health, adult, dating, or gambling words are left out, though that filter isn't a guarantee. Suggestions need a recent version of the extension.

## Starting a new task

Type what you want done into the bar at the bottom of the dashboard and press **Enter**. The page becomes the conversation: your message, the steps Dassi takes as it takes them, and its reply, with a box underneath to reply or to **Stop** the task.

Dassi works in a collapsed tab group of its own, so your current tab is left alone. **Open in Chrome** brings that tab forward with the side panel. Reply to continue the same conversation, including one you started in the side panel. You can reply once the task has ended or you've stopped it. When a step needs your OK, choose **Review in Chrome** to answer in the tab.

Conversations are text only and stay in the Chrome that ran them. This needs the latest extension version; with an earlier one, dassi opens a new tab with the side panel instead.

## Tips

- The dashboard refreshes every few seconds while its tab is visible, so new tasks and status changes show up on their own.
- It only shows tasks from the browser it's running in — it can't see tasks from a different computer or Chrome profile.
