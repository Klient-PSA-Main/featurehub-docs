---
title: "How do I email invoices in Klient versions 40 and up?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKu7CAG"
keywords: "email invoice not working, send invoice to customer, invoice email button gone, no longer available invoice, email an invoice pdf, attach invoice to email, send billing to client, invoice email deprecated, how to send invoice, mail invoice, email invoice button missing"
---

# How do I email invoices in Klient versions 40 and up?

> > **Note:** The **Email Invoice** feature has been reintroduced as a beta release in **Klient version 47** and as a generally available feature in **Klient version 48.8**. See [Send an Invoice PDF to Your Customer](https

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKu7CAG)*

---

## Question

When I click the **Email Invoice** button from an invoice record, I am directed to a page that says "No Longer Available". How can I email the invoice to my customer?

## Answer

>

**Note:** The **Email Invoice** feature has been reintroduced as a beta release in **Klient version 47** and as a generally available feature in **Klient version 48.8**. See [Send an Invoice PDF to Your Customer](https://krowsoftware.my.site.com/customer/s/article/Send-an-Invoice-PDF-to-Your-Customer) for more information. If you are using a Klient version between v40 and v48.7, keep reading below for further instructions.

The **Email Invoice** button has been deprecated in **Klient version 40**.

However, you can easily send a PDF invoice to your customer using the standard Salesforce Email functionalities.

1. From an Invoice record, generate the Invoice PDF using the **Preview PDF** button.
2. Download the Invoice PDF on your computer.
3. Access the **Files **related list of the Invoice.
4. Click **Add Files**, then click **Upload Files** in the popup window. Locate the Invoice PDF on your local drive and click **Done **once the file has finished uploading to the Invoice record.

  - You can also drag and drop your file on the **Files** component on the Invoice record page.

![2023-02-03_13-53-29.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMIb&feoid=00N1P00000A2Sfm&refid=0EM4z000005RFuN)

1. Access the **Activities** component of the Invoice record and click **Email**. *(See the instructions below if the Email action isn't readily available on your Invoice record.)*
2. Fill in the **Email **form:

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMIb&feoid=00N1P00000A2Sfm&refid=0EM4z000005RFYv)

A. Select at least one recipient
B. Select a Lightning email template (make sure that your email template contains a default email Subject).
C. Attach the uploaded file, which you can easily locate with the **Related Files** filter.
![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMIb&feoid=00N1P00000A2Sfm&refid=0EM4z000005RFYb)

D. Click the** Send** button.

## **Add the standard Email action to the Invoice page layout**

If the Email action button isn't showing on your Invoice record page, a system administrator can add the **Email **standard action button to the invoice page layout.

1. Access **Setup**.
2. From the **Objects Manager** tab, search for and open the **Invoice **object.
3. Go to **Page Layouts** and open the** Invoice Layout**.
4. In the page layout builder toolbar, select **Mobile & Lightning Action** then search for the standard **Email **action.
5. Drag and drop the **Email **action from the toolbar into the **Salesforce Mobile and Lightning Experience Actions** section of the page layout.

​​​​​​![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMIb&feoid=00N1P00000A2Sfm&refid=0EM4z000005RFh9)

1. Click **Save** at the top of the page layout builder toolbar.

## **Create a custom email action with predefined values**

A system administrator can create a new custom email action to help your team process invoices faster with prefilled email recipient and email body.

1. Access **Setup**.
2. From the **Objects Manager** tab, search for and open the **Invoice **object.
3. Go to **Buttons, Links and Actions** and click the **New Action** button.
4. Chose **Action Type** = **Send Email **and set a **Label **for the new action, such as Send Email. Click **Save**.
5. Click the **New **button next to **Predefined Fields Values **for your new action.

- To set a default recipient that matched the BIlling contact on the project, select **To Recipients** field, insert the following formula and click **Save**:

  - Krow__Invoice__c.Krow__Project__r.Krow__Contact__c

- To default the email sender to a global email address, as opposed to the users who will be clicking the send email button, select the **From **field, enter a verified org-wide email address and click **Save**.
- To set a default email Subject, select the **Subject **field, type in the desired email subject, and click **Save**. The Text must be within **"quotes"**.
- To set a default email message, select the **HTML Body **field, type in the desired message, and click **Save**. The HTML body can include HTML tags, images and merge fields, but must respect a certain format. Static text and HTML tags must be written within quotes and cannot contain line breaks, while merge fields must be written outside of quotes to render.

Example HTML body formula with a merge field:
![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMIb&feoid=00N1P00000A2Sfm&refid=0EM4z000005RFg1)

Example of a custom Send Invoice email action with 3 predefined values for the recipient, subject, and email body:
![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMIb&feoid=00N1P00000A2Sfm&refid=0EM4z000005RFgV)

1. Add your new custom action to the Invoice page layout **Salesforce Mobile and Lightning Experience Actions** section. Refer to the instructions above.
