---
title: "How can I generate Invoice PDFs for multiple invoices at once?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLD9CAO"
keywords: "bulk invoice pdfs, generate many invoices at once, mass produce invoice pdfs, multiple invoice pdf, batch invoice pdf, generate pdfs button list view, create several invoice pdfs, invoice pdf in bulk, select multiple invoices pdf, automate invoice pdfs, mass generate invoices"
---

# How can I generate Invoice PDFs for multiple invoices at once?

> As of **Klient version 47.0.1**, you can generate Invoice PDFs for multiple invoices in a single operation. ## **Manually generate multiple Invoice PDFs** A new button has been added to the **Invoice List View**, allowin

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLD9CAO)*

---

## Question

How can I generate Invoice PDFs for multiple invoice records at once?

## Answer

As of **Klient version 47.0.1**, you can generate Invoice PDFs for multiple invoices in a single operation.

## **Manually generate multiple Invoice PDFs**

A new button has been added to the **Invoice List View**, allowing you to generate Invoice PDFs for one or several invoices. From the Invoices tab, using any list view, select multiple invoices and click the **Generate PDFs **button. Klient will generate an invoice PDF for each of the selected records, add the each PDF to the Files related list of the corresponding invoice, and notify you by email once the operation has been completed.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMKC&feoid=00N1P00000A2Sfm&refid=0EM4z000005RoHI)

If the **Generate PDFs** button isn't readily available on the Invoices tab, a system administrator can add it with these simple steps:

1. Access **Setup**.
2. From the **Object Manager** tab, search for and access the **Invoice **object.
3. Go to **List View Button Layout **and use the dropdown option to edit the List View.
4. Find **Generate PDFs** in the list of Available Buttons and add it to the list of **Selected Buttons**.
5. Click **Save**.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMKC&feoid=00N1P00000A2Sfm&refid=0EM4z000005RoHD)

## **Automate the generation of multiple Invoice PDFs**

Using the new **Generate Invoice PDF Apex Action** (apex-Krow__GenerateInvoicePDFAPI) in a custom flow, you can now automate the generation of Invoice PDFs. Paired with the Generate Invoices API, you can automate both the generation of invoice records and their PDFs. Read more about these two APIs in the help articles below:

- [Generate Invoice PDF Apex Action](https://krowsoftware.my.site.com/customer/s/article/Generate-Invoice-PDF-API)
- [Generate Invoices Apex Action](https://krowsoftware.my.site.com/customer/s/article/Generate-Invoice-API)
