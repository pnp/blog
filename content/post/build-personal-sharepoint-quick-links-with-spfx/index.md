---
title: "Build personal SharePoint quick links from a shared catalogue with SPFx"
date: 2026-12-16T09:00:00-07:00
author: "Dmytro Poliak"
githubname: 0DmytroPoliak0
categories: ["Community post"]
images:
  - images/sharepoint-quick-links.png
tags: ["SharePoint", "SharePoint Framework (SPFx)", "React"]
type: "regular"
---

An intranet homepage needs a few links that everyone can find. Day to day, people often need a different set of shortcuts. In this SharePoint Framework (SPFx) project, site owners maintain a common catalogue and each person decides which links appear on their homepage. A second web part lets people save a page while they are browsing the intranet.

The example uses two SharePoint lists and two React web parts. You can use the full project or adapt the storage and catalogue pattern for another SPFx solution. [Get the MIT-licensed source and setup guide](https://github.com/0DmytroPoliak0/sharepoint-my-favorites-solution).

## Store the catalogue and personal choices separately

| SharePoint list | What it holds | Who uses it |
| --- | --- | --- |
| Link catalogue | Recommended links with a title, destination and optional support information | Site owners maintain the entries. Anyone using the web part needs read access. |
| Personal preferences | A list item for each user with a JSON attachment containing their saved links and order | Each user saves their own preferences. Configure and test item access in SharePoint. |

The homepage web part reads both lists. The page-level **Add to Favorites** web part uses the same personal storage service, so a link saved from another page appears in the homepage collection on the next load.

A favourite keeps its saved title, URL and description. If it came from the catalogue, the homepage also looks up current catalogue metadata. Decide which fields a future catalogue edit should change before you adopt this pattern. In this project, updating a catalogue destination does not rewrite the URL in existing favourites, so a site owner should plan around that when retiring links.

![Architecture diagram showing the homepage web part reading the link catalogue and both web parts using the personal preferences list](images/sharepoint-quick-links.png)

## Distinguish an empty collection from missing or invalid data

When someone visits the homepage for the first time, the web part can offer starter links. If someone deliberately clears their links and saves, the web part respects that empty collection. An invalid preferences file produces an error so that a parsing failure does not quietly display starter links in place of the saved collection.

The source includes tests for parsing and serialization, starter selection, catalogue metadata, paging, and ordering. The [storage service](https://github.com/0DmytroPoliak0/sharepoint-my-favorites-solution/blob/main/src/webparts/myFavourites/services/FavouritesStorageService.ts) reads and writes the attachment through the SharePoint REST API using the current user’s SPFx context.

## Try it on a SharePoint development site

1. Clone the repository and use the Node.js version pinned in the project. Run `npm ci` followed by `npm run build` to produce `sharepoint/solution/myfavourites.sppkg`. Follow the repository's configuration and provisioning notes to create the lists and deploy the package in your development environment.
2. Add a few example catalogue links such as **Training library** and **IT help**. Add the homepage quick-links web part (`MyFavourites`) to a homepage and the add-link web part (`AddFavourite`) to another page. Configure both web parts to use the same personal storage list.
3. From the homepage, save one catalogue link and one custom URL. Reorder the tiles, save, and reload. Try the drag grip in a narrow viewport or on a touch device, then save another page using **Add to Favorites**.
4. Repeat with two ordinary member accounts. Check that each account sees its own shortcuts and, using direct list access as well as the web parts, verify the intended item access. Use the tenant's list and item permissions to enforce access. A client-side filter controls the view only.
5. Remove all saved links and reload. The collection should stay empty after saving. Use a new test account to verify that starter links still appear on a first visit.

The current catalogue reader requests up to 500 entries. If your catalogue is larger, add continuation handling before using the same reader for it. Start with a small development catalogue to check that the two web parts and their lists are configured together. [Source, configuration and build instructions](https://github.com/0DmytroPoliak0/sharepoint-my-favorites-solution#development).
