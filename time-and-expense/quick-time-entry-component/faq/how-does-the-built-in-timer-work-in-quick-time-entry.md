---
title: "How does the built-in timer work in Quick Time Entry?"
type: "FAQ"
feature: "Quick Time Entry Component"
category: "Time & Expense"
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009Q6XKAU"
keywords: "timer, stopwatch, play, pause, stop, hours, time tracking, timer after logout, session timeout timer, still there we're about to log you out, timer lost, timer keeps running after login, browser cookie timer"
---

# How does the built-in timer work in Quick Time Entry?

> The built-in timer tracks elapsed time in HH:MM:SS format.

*FAQ · [Quick Time Entry Component](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009Q6XKAU)*

---

## Question

How does the built-in timer work in Quick Time Entry?

## Answer

The built-in timer tracks elapsed time in HH:MM:SS format. Click Play to start timing, Pause to temporarily stop (click again to resume), and Stop to save the elapsed time. When you click Stop, the timer automatically populates the Hours field with the calculated time. Timer state persists across page navigation using browser cookies, so you can navigate to other Salesforce pages and come back without losing your tracked time. The timer requires a Project (and Task, if configured) to be selected before it can start.

**What happens if Salesforce logs me out while the timer is running?**

The timer runs in your browser, not in Salesforce. Its start time is kept in a browser cookie, and nothing is saved to Salesforce until you click Stop and save the entry. The timer does not count as activity for Salesforce, so the standard idle-session warning can still appear while it runs. An administrator can lengthen the timeout in **Setup > Session Settings**.

If your session times out, log back in in the same browser and reopen the same record. If the browser kept the timer’s cookie, the timer shows the time since you started, including the time you were logged out. Clearing cookies, or switching to another browser or device, loses the running timer, and closing the browser can lose it too. Only one timer runs at a time. To be safe, click Stop and save your entry before you log out or leave your computer for a long time.

For example, you start the timer at 9:00 and your session times out at 9:30. You log back in at 9:45 in the same browser and reopen that record, and the timer shows about 45 minutes. If it shows zero, the cookie was lost, so enter the time by hand.

The built-in timer tracks elapsed time in **HH:MM:SS** format.

1. Click **Play** to start timing
2. Click **Pause** to temporarily stop (click again to resume)
3. Click **Stop** to finish — the elapsed time automatically populates the Hours field

**State persistence:** Timer state is saved in browser cookies. You can navigate to other Salesforce pages and return to Quick Time Entry without losing your tracked time.

**Requirement:** A Project (and Task, if configured) must be selected before the timer can start. The Play button remains disabled until these fields are filled.

**What happens if Salesforce logs me out while the timer is running?**

The timer runs in your browser, not in Salesforce. Its start time is kept in a browser cookie, and nothing is saved to Salesforce until you click Stop and save the entry. The timer does not count as activity for Salesforce, so the standard idle-session warning can still appear while it runs. An administrator can lengthen the timeout in **Setup > Session Settings**.

If your session times out, log back in in the same browser and reopen the same record. If the browser kept the timer’s cookie, the timer shows the time since you started, including the time you were logged out. Clearing cookies, or switching to another browser or device, loses the running timer, and closing the browser can lose it too. Only one timer runs at a time. To be safe, click Stop and save your entry before you log out or leave your computer for a long time.

For example, you start the timer at 9:00 and your session times out at 9:30. You log back in at 9:45 in the same browser and reopen that record, and the timer shows about 45 minutes. If it shows zero, the cookie was lost, so enter the time by hand.
