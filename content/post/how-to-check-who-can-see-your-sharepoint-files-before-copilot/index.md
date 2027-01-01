---
title: "How to check who can see your SharePoint files before you turn on Copilot"
date: 2026-12-28T10:00:00-03:00
author: "Dakota"
githubname: DakotaB75
categories: ["Community post"]
images:
- images/cover.png
tags: []
type: "regular"
---

Your company wants AI. Someone saw a demo, someone else is already asking for a license, and the question on the table is "how much does it cost?"

I would start with a different one: **if every person in your company could find any file they already have access to, just by asking, would you be comfortable?**

That is the change Copilot brings. According to [Microsoft's documentation](https://learn.microsoft.com/en-us/microsoft-365/copilot/microsoft-365-copilot-privacy), Copilot only surfaces organizational data that the person has at least permission to view. It doesn't break your permissions. It uses the ones you have, including those nobody has looked at in years.

Large organizations have a team for this. Many small businesses don't, so here are five checks in plain language. You need someone with SharePoint administrator access and a list of the information you'd least like to see in the wrong hands.

**The short version:**

- Review the permissions on your three most sensitive sites.
- Check whether you allow links that open without signing in.
- Find what is shared with the whole company.
- Review the guests nobody recognizes.
- Keep one current version of each key document.

## 1. How to see who can open a SharePoint site

Don't try to review everything. Start with three places: **salaries and HR, finance, and customer contracts**.

For each one, open the SharePoint site, go to **Settings > Site permissions**, and read the names out loud with the person who owns that information. Check the folders inside too, because they can have their own permissions.

Ask one question per name: *does this person need this today?*

## 2. How to check for links that open without signing in

"I'll just send you the link" is how many files end up shared with more people than anyone intended.

In the SharePoint admin center, go to **Policies > Sharing**. Microsoft notes that, [by default, SharePoint uses the most permissive sharing option](https://learn.microsoft.com/en-us/microsoft-365/copilot/get-ready-copilot-sharepoint-advanced-management). The one to look for is **Anyone**: whoever has the link can open the file without signing in.

That screen shows what your company *allows*, not every link that exists. To see which sites are creating the most links, use the **Sharing links** report under **Reports > Data access governance**. It depends on your license, and it covers the last 28 days.

If you need those links, you can make them expire or limit them to viewing. Before you restrict them, ask your team which ones customers or suppliers still use.

## 3. How to spot files shared with the whole company

Look for a group called **Everyone except external users**. It means exactly that: all your internal users.

It's fine for the holiday calendar. It isn't for a spreadsheet with everyone's salary. This is the check I'd never skip, because that file could be sitting there quietly today, and Copilot makes it much easier to find.

## 4. How to review your guests

The accountant you changed. The agency from an old campaign. The supplier who needed one document, once.

Open the **Guests** page in the Microsoft 365 admin center and go through the list. If nobody can explain why a guest is there, find out before you go any further.

## 5. How to stop Copilot from using old documents

This one is about quality, not security. If you have three price lists and two are out of date, a person might know which one to use. An assistant may not. No setting guarantees it will always choose the right one, but you can make the right one easier to find.

For each important topic, choose **one current document, one place, and one owner**. Archive the rest.

## How to keep a site out of Copilot while you review it

[Restricted Content Discovery](https://learn.microsoft.com/en-us/sharepoint/restricted-content-discovery) keeps a SharePoint site out of Copilot responses and organization-wide search while you review it. Three things to know:

- It requires a Copilot license in your organization.
- It works on SharePoint sites, not on OneDrive.
- It **doesn't change permissions**. Anyone who had access can still open the files directly, so treat it as a pause, not a fix.

With SharePoint Advanced Management, you also get [data access governance reports](https://learn.microsoft.com/en-us/sharepoint/data-access-governance-reports) that show which sites have the broadest access. They save a lot of manual work.

## A simple plan for one week

| Day | What to do | Who |
|---|---|---|
| Monday | List your three most sensitive places | Management |
| Tuesday | Review who can open them | Owner of each area |
| Wednesday | Review links, company-wide sharing and guests | SharePoint administrator |
| Thursday | Choose the current version of key documents | Each area |
| Friday | Test with two people in different roles | Everyone involved |

For Friday's test, ask both people to search for the same sensitive topics: *salaries, contracts, passwords*. If someone finds something they shouldn't, you've just found your next task, before the rollout and not after it.

## The license is the easy part

Buying Copilot takes minutes. Knowing who can see what takes a bit longer, and it's worth doing **even if you never buy it**.

Start with one folder this week. Which one would worry you most?

---

## Want to do this with someone by your side?

I'm **Dakota**, from Mar del Plata, Argentina. I work in cloud and security at **Anessi Consultoría Informática**, a Microsoft and Fortinet partner for small and medium-sized businesses.

We can help you:

- **Before Copilot:** review permissions, links and guests, and decide what to fix first.
- **Every month:** with **IT Continuo**, we act as your external IT department, covering support, networks, backups, Microsoft cloud and security policies.

**Write to me at [dakota@anessiconsultoria.com.ar](mailto:dakota@anessiconsultoria.com.ar)** with the subject "Copilot". Tell me how many people work in your company and what worries you most, and we'll start there. *También atendemos en español.*
