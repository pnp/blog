---
title: "SharePoint Framework Toolkit v4.24.0 minor release"
date: 2026-12-08T01:00:00.000Z
# post thumb
images:
  - images/main.png
#author
author: "Saurabh Tripathi"
githubname: Saurabh7019
# description
description: "SharePoint Framework Toolkit is a Visual Studio Code extension that aims to boost your productivity in developing and managing SharePoint Framework solutions, helping at every stage of your development flow, from setting up your development workspace to deploying a solution straight to your tenant without the need to leave VS Code. With the SharePoint Framework, you can use modern web technologies and tools in your preferred development environment to build productive experiences and apps that are responsive and mobile-ready, allowing you to create solutions to extend SharePoint, Microsoft Teams, Microsoft Viva Connections, Outlook, and Microsoft365.com."
Summary: "SharePoint Framework Toolkit is a Visual Studio Code extension that aims to boost your productivity in developing and managing SharePoint Framework solutions, helping at every stage of your development flow, from setting up your development workspace to deploying a solution straight to your tenant without the need to leave VS Code. With the SharePoint Framework, you can use modern web technologies and tools in your preferred development environment to build productive experiences and apps that are responsive and mobile-ready, allowing you to create solutions to extend SharePoint, Microsoft Teams, Microsoft Viva Connections, Outlook, and Microsoft365.com."
# Taxonomies
categories: ["Community post"]
tags: ["VS Code", "SharePoint Framework", "SPFx"]
type: "regular"
---

## 🗒️ Quick intro

[SharePoint Framework Toolkit](https://marketplace.visualstudio.com/items?itemName=m365pnp.viva-connections-toolkit) is a Visual Studio Code extension that aims to boost your productivity in developing and managing [SharePoint Framework solutions](https://learn.microsoft.com/sharepoint/dev/spfx/sharepoint-framework-overview?WT.mc_id=m365-15744-cxa) helping at every stage of your development flow, from setting up your development workspace to deploying a solution straight to your tenant without the need to leave VS Code, it even allows you to create a CI/CD pipeline to introduce automated deployment of your app and also comes along with AI capabilities which will allow you to manage your SharePoint Online tenant straight from GitHub Copilot chat extension.

Sounds cool 😎? Let's see some new enhancements we added in this minor release

## SPFx 1.24.2 support

SPFx Toolkit now supports [SharePoint Framework v1.24.2](https://learn.microsoft.com/sharepoint/dev/spfx/release-1.24.2).

When setting up your development environment with the **Install dependencies** action, you may now pick SPFx 1.24.2 and SPFx Toolkit will install all the matching dependencies for you.

![Install dependencies for SPFx 1.24.2](images/install-spfx-1-24-2.png)

The **Validate local setup** action checks that your environment is ready for SPFx 1.24.2.

![Validate local setup for SPFx 1.24.2](images/validate-local-setup-spfx-1-24-2.png)

Already have an existing project? The **Upgrade project SPFx version** action now lets you upgrade it to SPFx 1.24.2. You will get a detailed report with all the steps required to upgrade your project. And once you are on SPFx 1.24.2, the **Validate project correctness** action will check your project against the new version and point out anything that doesn't match.

Under the hood, we updated the CLI for Microsoft 365 dependency to the latest version, which brings support for the new SPFx version to the upgrade, validation and local setup checks.

## Bulk operations for apps in an app catalog

You may now perform an action on all apps in an app catalog in one go, instead of going app by app.

In the **Account** panel, expand the **SharePoint** node, hover over your tenant or site collection app catalog and select the **Bulk Actions...** menu. You will find the following operations:

- **Bulk: Deploy All Apps** - deploys all apps that are not deployed yet
- **Bulk: Retract All Apps** - retracts all deployed apps
- **Bulk: Remove All Apps** - removes all apps from the app catalog
- **Bulk: Enable All Apps** - enables all disabled apps
- **Bulk: Disable All Apps** - disables all enabled apps
- **Bulk: Install All Apps** - installs all apps from the app catalog to a site
- **Bulk: Uninstall All Apps** - uninstalls all apps from a site
- **Bulk: Upgrade All Apps** - upgrades all apps on a site to the latest version available in the app catalog

![Bulk operations for apps in an app catalog](images/bulk-operations.png)

Each operation only picks the apps it applies to, for example Bulk Deploy skips apps that are already deployed. SPFx Toolkit asks you to confirm before running the operation, and you may follow the progress for each app in the output window.

## Switch between saved app registrations

You may now switch between saved app registrations without signing out first, which is handy when working with multiple tenants.

Use the **Switch app registration** action in the **Account** panel, either from the list under your account or using the icon next to it. You may also run the `SPFx Toolkit: Switch app registration` command from the command palette.

![Switch app registration](images/switch-app-registration.png)

Pick the app registration you want to use and SPFx Toolkit will sign you out and sign you back in with it in one step. If you dismiss the list, your current session stays untouched.

## Smoother sign-in experience

We fixed an issue where the Microsoft 365 sign-in page could open in the browser on its own when starting VS Code.

SPFx Toolkit now checks your sign-in status only once on start, without triggering an interactive sign-in. If your session has expired, SPFx Toolkit shows you as signed out, and you may sign in again whenever you need to.

## 👏 You ROCK 🤩

This release would not have been possible without the help of some really awesome folks who stepped in and joined our journey in creating the best-in-class SharePoint Framework tooling in the world. We would like to express our huge gratitude and shout out to:

- [Adam Wójcik](https://github.com/Adam-it)
- [Nico De Cleyre](https://github.com/nicodecleyre)
- [Saurabh Tripathi](https://github.com/Saurabh7019)

## 🗺️ Future roadmap

We don't plan to stop, we are already thinking of more awesome features we plan to deliver in upcoming releases. Top of our mind currently is:

- More AI capabilities to help you manage your SharePoint Online tenant even better
- Support for upcoming SPFx releases as soon as they are out

If you want to check what we are planning, check out our [issues](https://github.com/pnp/vscode-viva/issues). Feedback is appreciated 👍.

## 👍 Power of the community

This extension would not have been possible if it hadn’t been for the awesome work done by the [Microsoft 365 & Power Platform Community](https://pnp.github.io/). Each sample gallery: SPFx web parts & extensions, ACE samples & scenarios, and Copilot Apps, is populated with the contributions made by the community. Many of the functionalities of the extension, like upgrading, validating, and deploying your SPFx project, would not have been possible if it weren’t for the [CLI for Microsoft 365](https://pnp.github.io/cli-microsoft365/) tool. I would like to thank all of our awesome contributors sincerely! Creating this extension would not have been possible if it weren’t for the enormous work done by the community. You all rock 🤩.

![PnP community](images/parker-pnp.png)

If you would like to participate, the community welcomes everybody who wants to build and share feedback around Microsoft 365 & Power Platform. Join one of our [community calls](https://pnp.github.io/#community) to get started, and be sure to visit 👉 https://aka.ms/community/home.

## 🙋 Wanna help out?

Of course, we are open to contributions. If you would like to participate, do not hesitate to visit our [GitHub repo](https://github.com/pnp/vscode-viva) and start a discussion or engage in one of the many issues we have. We have many issues that are just ready to be taken. Please follow our [contribution guidelines](https://github.com/pnp/vscode-viva/blob/main/contributing.md) before you start.
Feedback (positive or negative) is also more than welcome.

## 🔗 Resources

- [SPFx Toolkit Docs](https://aka.ms/spfx/toolkit)
- [Download SharePoint Framework Toolkit at VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=m365pnp.viva-connections-toolkit)
- [Download SharePoint Framework Toolkit at Open VSX Registry](https://open-vsx.org/extension/m365pnp/viva-connections-toolkit)
- [SPFx Toolkit GitHub repo](https://github.com/pnp/vscode-viva)
- [Microsoft 365 & Power Platform Community](https://pnp.github.io/#home)
- [Join the Microsoft 365 & Power Platform Community Discord Server](https://discord.gg/YtYrav2VGW)
- [Join the Microsoft 365 Developer Program](https://developer.microsoft.com/en-us/microsoft-365/dev-program)
