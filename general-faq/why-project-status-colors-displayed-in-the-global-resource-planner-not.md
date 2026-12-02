---
title: "Why Project Status Colors displayed in the Global Resource Planner not matching the colors set on the Project Status Mapping tab?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000Px3wCAC"
keywords: "project status colors wrong in resource planner, status color not matching mapping, project status mapping colors, custom status color codes, resource planner color mismatch, project status color codes custom setting, api name status color mismatch"
---

# Why Project Status Colors displayed in the Global Resource Planner not matching the colors set on the Project Status Mapping tab?

> The **Project Status Mapping** tab offers a convenient interface to set the color of each Project Status value. When a Klient Admin changes the colors, or any values, using the Project Status Mapping tab, those colors an

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000Px3wCAC)*

---

## Question

Why Project Status Colors displayed in the Global Resource Planner not matching the colors set on the Project Status Mapping tab?

## Answer

The **Project Status Mapping** tab offers a convenient interface to set the color of each Project Status value. When a Klient Admin changes the colors, or any values, using the Project Status Mapping tab, those colors and values are saved into custom setting fields. Ultimately, it's the values from the custom setting fields that are used by the various Klient interfaces. Namely, the **Project Status Color Codes **field under Klient Configuration custom setting is what determines what colors are displayed in the Resource Planner when it comes to Project Statuses.

It is important to note that the system looks for the **API Name** of the various Project Statuses rather than the value itself. Therefore if you have customized the Project Status field to add custom statuses where the picklist values and API names differ, you might be required to modify the **Project Status Color Codes **custom setting to reflect the right API name.

![API.jpg](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMGq&feoid=00N1P00000A2Sfm&refid=0EM4z000006guAY)
