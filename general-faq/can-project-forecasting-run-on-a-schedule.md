---
title: "Can Project Forecasting run on a schedule?"
type: "FAQ"
feature: ""
category: ""
published: "2026-11-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkJ6CAK"
keywords: "schedule project forecast, automate forecasting, nightly forecast job, recurring project forecast, forecast scheduler setup, run forecast automatically, projectforecastscheduler, scheduled apex forecast, monthly forecast automation, auto update forecasts, forecast batch job, forecast recalculation apex, ProjectForecastAPI, recalculate forecast from flow, forecast api, trigger forecast recalculation"
---

# Can Project Forecasting run on a schedule?

> You can set the Project Forecast job to run automatically based on a defined schedule. 1. In **Setup**, go to **Apex Classes**. 2. Click the **Schedule Apex** button at the top of the page. ![Image_2022-05-10_16-29-34.pn

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkJ6CAK)*

---

## Question

Can I set up Project Forecasting to run on a schedule?

## Answer

You can set the Project Forecast job to run automatically based on a defined schedule.

1. In **Setup**, go to **Apex Classes**.
2. Click the **Schedule Apex** button at the top of the page.

![Image_2022-05-10_16-29-34.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000EUe9&feoid=00N1P00000A2Sfm&refid=0EM4z000005QnBL)

1. Give a name to your scheduled job and find the Apex Class named **ProjectForecastScheduler**.
2. Set the desired **frequency**, a **start and end date**, and the** time** of the day the process will run. If you want the process to run indefinitely, set an end date in a very distant future.

> **Note:** We recommend you to run this process at night so the system has time to complete before users log in in the morning. ![Image_2022-05-10_16-31-11.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000EUe9&feoid=00N1P00000A2Sfm&refid=0EM4z000005QnBQ)

1. Click **Save**.

Your scheduled job will create and update monthly Project Forecast records for 1 month in the past and 12 months in the future every time it runs for any project with the following parameters:

- Billable = TRUE
- Archived = FALSE
- Project Template = FALSE
- Public Project Template = FALSE
- Task Template = FALSE

Don't worry about duplicates. Klient will ensure that a project doesn't have more than 1 project forecast record for a given month.

You can monitor your newly scheduled job by navigating to **Schedule Jobs** using the Quick Find box.

This list will indicate the last time the job ran and when it is scheduled to run next. You can also change the frequency, dates, or run time of your scheduled job from this page.
![Image_2022-05-10_16-32-26.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000EUe9&feoid=00N1P00000A2Sfm&refid=0EM4z000005QnBa)

**Run it on demand from Flow or Apex**

You can also recalculate the forecast for specific projects whenever you need, without waiting for the scheduled job. In Flow, add the Apex action **ProjectForecastAPI**. In Apex, call `Krow.ProjectForecastAPI.ProjectForecast`. Both take a list of project Ids, a **Start Date** and an **End Date**. The dates are rounded out to whole months, and the recalculation runs as a background job.

> **Good to know:** the method reads only the first item of the list you pass it, so put all your project Ids into one item. Leave the project list empty and every billable project is recalculated. The forecast records for the months in the range are replaced with new records.
