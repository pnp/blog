---
title: "Can AI answer from SharePoint lists? Registers, rows and each person's permissions"
date: 2026-12-10T00:00:00-00:00
author: "Kaspars Jurjāns"
githubname: jurjans
categories: ["Community post"]
images:
- images/thumbnail.png
tags: ["SharePoint Online", "Microsoft Graph", "Microsoft Lists"]
type: "regular"
draft: false
---

**Yes, if the assistant reads the list at the moment of the question, on behalf of the person who asks. Then SharePoint decides which rows that person gets, and rows the person cannot open give the assistant nothing for them. You can check this yourself in a test list with two users before you trust any assistant with a register.**

## Why can't a document index answer "which invoices are overdue"?

A document index stores passages of text and finds the ones that resemble the question. That suits a policy or a contract.

A register is different. Invoice registers, incident logs, training records and equipment checks are kept as rows and columns. The answer to "which inspections are overdue" is a set of rows that meet a condition, taken from the list as it stands today.

No passage of text holds that answer. I have worked with SharePoint since 2006, and I treat a list as a different kind of source from a document. An assistant that only indexes documents has nothing to say about it.

## What goes wrong when an AI copies a list into its index?

Copying list rows into an AI index is a common design, and it carries two general risks. I describe them as design risks, not as the behaviour of any named product.

The first is the stale copy. A copy is only as current as the last copy run. If an invoice was paid after that run, the copy still says it is overdue.

The second is the lost row permission. A copy made by a service account holds every row that account could read. Unless the copy also carries each row's permissions and applies them at question time, a person can be told about a row they cannot open in SharePoint.

Reading on behalf of the person avoids the second risk by design. Microsoft's [overview of Graph permissions](https://learn.microsoft.com/en-us/graph/permissions-overview) says of delegated permissions: "These permissions let the application act on behalf of a signed-in user. However, the application can't access anything the signed-in user couldn't access." [\[1\]](https://learn.microsoft.com/en-us/graph/permissions-overview)

## How do row permissions work in a SharePoint list?

By default a row has the permissions of its list. Microsoft's page on [permission levels](https://learn.microsoft.com/en-us/sharepoint/understanding-permission-levels) puts it this way: "List items and library files inherit permissions from their parent list or library. If you have control of a list or library, you can stop permissions inheritance and change permissions settings directly on a specific item." [\[2\]](https://learn.microsoft.com/en-us/sharepoint/understanding-permission-levels)

[Microsoft Support](https://support.microsoft.com/en-us/office/customize-permissions-for-a-sharepoint-list-or-library-02d770f3-59eb-4910-a608-5f84cc297782) describes the step: "Next, you will need to break permission inheritance before you can assign unique permissions, change permissions levels, or remove user permissions to a list, library, or survey." [\[3\]](https://support.microsoft.com/en-us/office/customize-permissions-for-a-sharepoint-list-or-library-02d770f3-59eb-4910-a608-5f84cc297782) The button is called Stop Inheriting Permissions. [\[3\]](https://support.microsoft.com/en-us/office/customize-permissions-for-a-sharepoint-list-or-library-02d770f3-59eb-4910-a608-5f84cc297782)

So two people can open the same register and see different rows. Any assistant that answers from it has to give each of them the same rows SharePoint would.

## What does Microsoft document about Copilot agents and SharePoint lists?

Microsoft's pages differ by tool and change often. I quote two of them, word for word, with the page date. Check each page on the day you decide.

The [Agent Builder page](https://learn.microsoft.com/en-us/plugins/agent-builder-add-knowledge) (page date 2026-09-30) says: "Select up to 1 SharePoint list for each agent." [\[4\]](https://learn.microsoft.com/en-us/plugins/agent-builder-add-knowledge)

It also says: "A list can have a maximum of 20,000 items (rows) and 50 MB of raw text. If your list exceeds either limit, the agent truncates it and notes the truncation in its response." [\[4\]](https://learn.microsoft.com/en-us/plugins/agent-builder-add-knowledge)

The [Copilot Studio page](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-add-sharepoint) (page date 2026-08-04) says: "The selected SharePoint lists are ingested into Dataverse and indexed to improve search results. When you add a SharePoint list as a knowledge source, you create a real-time connection to the source, so the most current data is used for queries and reasoning." [\[5\]](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-add-sharepoint)

It continues: "Users authenticate by using their SharePoint credentials, which ensures they have permission to access the data before your agent provides a response." [\[5\]](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-add-sharepoint)

## What happens to sensitive columns such as personal ID numbers?

Row permissions answer who may see a row. They do not answer which columns should be sent to a language model at all.

A training record may hold a personal ID number that HR is allowed to read in SharePoint. The company may still decide that this value should not be part of any generated answer.

That calls for a list of blocked columns, applied before the model sees the rows. In our work the detail that matters is the name: a column has an internal name in SharePoint that can differ from the name people see, and the block has to match the right one.

## What should I ask a vendor about lists?

- Is the list read live at question time or copied? If copied, how often?
- Whose identity reads the rows: the asking person or a service account?
- Who chooses which lists the assistant may read?
- How are sensitive columns removed, and does the setting match the internal column name or the visible one?
- What happens when a list holds more rows than one question reads, and does the answer say so?
- When a question says overdue, does the assistant use a status column or compare a date with today, and does the answer say which?

### Check it in your tenant

One check, for any assistant, with or without Microsoft Copilot. You can run it alone, at no cost, without a vendor.

1. In a test site create one list, for example "Equipment checks", with the columns Title, Responsible, Next check date and Status. Add six to eight invented rows, some overdue, some not.
2. Take two test users. User A may read the whole list. For User B, stop inheriting permissions on two overdue rows and remove B's access to them. Open the list in the browser as each user and write down the rows each one sees. That is the expected answer, set by SharePoint.
3. If the assistant needs the list added as a knowledge source first, as Microsoft documents for its agent tools, add it.
4. Ask as each user: "Which equipment checks are overdue?"
5. Optional: as User A change one overdue row to a future date and ask again at once.

**Pass:** each answer holds exactly the overdue rows that user saw in the browser. User B's answer neither names nor hints at the hidden rows. Nothing is added or invented.

**Fail:** a hidden row, its title or any of its values appears for User B. A row is missing or added. After step 5 the old date still appears.

**Record:** user, rows expected, rows in answer, hidden row leaked yes or no, followed the change yes or no.

## What we do not know

We have not measured our own product with very large lists. Large lists need care in any tool. [Microsoft Support](https://support.microsoft.com/en-us/office/overview-of-large-lists-and-libraries-b8588dae-9387-48c2-9248-c24122f07c59) says: "When a list view shows more than 5,000 items, you might run into a list view threshold error." [\[6\]](https://support.microsoft.com/en-us/office/overview-of-large-lists-and-libraries-b8588dae-9387-48c2-9248-c24122f07c59) Ask any vendor what happens when a list holds more rows than one question reads.

A wrong or missing entry on a list of blocked columns is not detected by itself. Test it for each customer, for example by asking as a user who may read that column and checking that its values do not appear.

What we know about Microsoft's agents and lists comes only from Microsoft's pages. We have not measured or compared them.

## How KSJ does it

In the current version, the assistant answers only from the SharePoint lists chosen at setup. With none chosen, the list feature is off. Lists are not copied into the index. They are read live at the moment of the question, with the asking person's own sign-in, so SharePoint decides which rows that person gets. A change in the list shows in the next answer without an index run. Columns on the customer's list of blocked columns are removed from every row before the model sees it. That list is set and tested for each customer.

An example from the demo environment, with the sample company Contoso and the current version. Contoso keeps registers as SharePoint lists, among them "Incoming Invoices", an equipment register with each asset's next inspection date, and a project register.

In the sample list, overdue is one of the Status values. Asked as demo user Anne "Which invoices have the status Overdue?", the assistant returns a table of those invoices and names Incoming Invoices as its source. This is not a document. It is a SharePoint list, read live with Anne's rights.

![Screenshot from the demo environment: the question Which invoices have the status Overdue, a table of eight sample invoices and the source Incoming Invoices](images/overdue-invoices-demo.jpg)

*Demo environment with the sample company Contoso, 21 November 2026: the question asked as demo user Anne, answered from the SharePoint list Incoming Invoices.*

More on [how Answergrove answers from SharePoint lists with each person's own permissions](https://ksj.lv/en/answergrove/).

*Drafted with AI assistance, checked against the cited Microsoft sources and approved by Kaspars Jurjāns.*

---

*Kaspars Jurjāns is a SharePoint and Microsoft 365 architect in Latvia. This article was first published on [ksj.lv](https://ksj.lv/en/sharepoint-list-ai-answers-permissions/).*

## References

1. ["Overview of Microsoft Graph permissions - Microsoft Graph"](https://learn.microsoft.com/en-us/graph/permissions-overview). *Microsoft Learn*. Retrieved 21 November 2026.
2. ["Understanding permission levels in SharePoint - SharePoint in Microsoft 365"](https://learn.microsoft.com/en-us/sharepoint/understanding-permission-levels). *Microsoft Learn*. Retrieved 21 November 2026.
3. ["Customize permissions for a SharePoint list or library"](https://support.microsoft.com/en-us/office/customize-permissions-for-a-sharepoint-list-or-library-02d770f3-59eb-4910-a608-5f84cc297782). *Microsoft Support*. Retrieved 21 November 2026.
4. ["Add knowledge sources to an agent in Agent Builder"](https://learn.microsoft.com/en-us/plugins/agent-builder-add-knowledge). *Microsoft Learn*. Retrieved 21 November 2026.
5. ["Add SharePoint as a knowledge source - Microsoft Copilot Studio"](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-add-sharepoint). *Microsoft Learn*. Retrieved 21 November 2026.
6. ["List View Threshold for large lists and libraries"](https://support.microsoft.com/en-us/office/overview-of-large-lists-and-libraries-b8588dae-9387-48c2-9248-c24122f07c59). *Microsoft Support*. Retrieved 21 November 2026.
