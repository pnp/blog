---
title: "CLI for Microsoft 365 2026 Wrapped"
date: 2026-12-31T01:00:00.000Z
author: "Milan Holemans"
githubname: milanholemans
categories:
  - CLI for Microsoft 365
images:
  - images/banner-cli-m365.png
tags: [CLI for Microsoft 365]
type: popular
---

[CLI for Microsoft 365](https://aka.ms/cli-m365) is a cross-platform command-line tool that allows you to manage your Microsoft 365 tenant and SharePoint Framework projects. 2026 was a big year for us: a new major version, a whole new area of Outlook commands, our first commands for managing agents, and more downloads than ever before. Let's unwrap it!

![CLI for Microsoft 365 2026 Wrapped: an overview of the year in numbers, with releases, new commands, commits per month, highlights, and contributors](./images/cli-wrapped-2026.png)

## The year in numbers

Here's what we've been up to this year:

- 891 commands in the CLI, including the ones coming in v12.2
- 42 new commands released
- 11 releases, from v11.4 to v12.1
- 81 beta releases
- 319 PRs merged
- 425 issues closed
- 451 commits, with October as our busiest month
- 32 contributors, 19 of whom contributed for the first time

Outlook got the most new commands this year (15), closely followed by SharePoint (13). The others went to SharePoint Embedded (5), Microsoft Entra ID (3), Power Platform and Viva (2 each), and Microsoft Teams and SharePoint Premium (1 each).

## v12: safer by default

In November we released v12, our major release of the year. Major releases are our chance to make changes that we can't make in a minor version, and this time we focused on keeping your data and credentials safe:

- **Your tokens are stored securely.** The CLI now keeps them in the credential store of your operating system instead of in a plain JSON file.
- **Safer removal defaults for SharePoint and SharePoint Embedded.** Removed items now go to the recycle bin by default. To delete something permanently, use the new `--permanent` flag.
- **Existing files aren't overwritten by accident.** `spo file add` only replaces a file when you specify `--overwrite`.

v12 contains 10 breaking changes in total. If you haven't upgraded yet, the [v12 upgrade guidance](https://pnp.github.io/cli-microsoft365/v12-upgrade-guidance) lists each of them with the exact steps to update your scripts. You can also read more in the [v12.0 release blog post](https://pnp.github.io/blog/cli-for-microsoft-365/cli-for-microsoft-365-v12-0/).

## Your calendar, from the command line

At the start of the year, the CLI had no commands for working with calendars. Now you can manage calendars, calendar groups, and events, all without opening Outlook. Need to plan a meeting?

```sh
m365 outlook event add --subject "Weekly sync" --start "2027-01-04T09:00:00" --end "2027-01-04T09:30:00"
```

To see everything you can do, start with the [outlook event add](https://pnp.github.io/cli-microsoft365/cmd/outlook/event/event-add) and [outlook calendar list](https://pnp.github.io/cli-microsoft365/cmd/outlook/calendar/calendar-list) commands.

## Ready for agents

Agents were everywhere this year, and the CLI is no exception. You can now list the [agents](https://pnp.github.io/cli-microsoft365/cmd/entra/agent/agent-list), [agent blueprints](https://pnp.github.io/cli-microsoft365/cmd/entra/agent/agent-blueprint-list), and [agent blueprint principals](https://pnp.github.io/cli-microsoft365/cmd/entra/agent/agent-blueprintprincipal-list) in your tenant, and [add an agent to a SharePoint site](https://pnp.github.io/cli-microsoft365/cmd/spo/agent/agent-add).

It works the other way around too. We added a [skill](https://github.com/pnp/cli-microsoft365/tree/main/skills/clim365) that teaches AI assistants how to use CLI for Microsoft 365, so they look up the right command and options instead of guessing.

## More control over SharePoint

SharePoint remains the largest area of the CLI, and it kept growing:

- Archive and unarchive individual [files](https://pnp.github.io/cli-microsoft365/cmd/spo/file/file-archive) and [folders](https://pnp.github.io/cli-microsoft365/cmd/spo/folder/folder-archive)
- Retrieve the [settings](https://pnp.github.io/cli-microsoft365/cmd/spo/brandcenter/brandcenter-settings-list) and [colors](https://pnp.github.io/cli-microsoft365/cmd/spo/brandcenter/brandcenter-colors-list) of your brand center
- [Unpublish modern pages](https://pnp.github.io/cli-microsoft365/cmd/spo/page/page-unpublish)
- Manage [permissions on SharePoint Embedded containers](https://pnp.github.io/cli-microsoft365/cmd/spe/container/container-permission-add)

## Keeping up with SharePoint Framework

The SharePoint Framework moved fast this year, and so did we. We added support for SPFx v1.23 and v1.24, up to the latest v1.24.2, so you can [upgrade your projects](https://pnp.github.io/cli-microsoft365/cmd/spfx/project/project-upgrade) and [check your development environment](https://pnp.github.io/cli-microsoft365/cmd/spfx/spfx-doctor) for the latest version. The commands that add a GitHub workflow or Azure DevOps pipeline to your project now support the new Heft-based toolchain as well.

## Under the hood

Not all of our work shows up as a new command. This year we also:

- Moved most of our commands to Zod, which gives you more consistent validation of the options you specify
- Documented the minimal permissions for many more commands, so you can grant your app only the access that it needs
- Moved to TypeScript 7 and added support for Node.js 26

## How you used the CLI

You kept us busy, but we clearly kept you busy too:

- **More than 1.26 million npm downloads**, nearly 3.7 times as many as in 2025
- **15 September** was our busiest day, with 32,467 downloads
- **Around 157 million recorded uses** between January and October
- **`request`** was the most used command every month from March to October. It lets you call any Microsoft 365 API, even when we don't have a dedicated command for it yet
- **Linux** ran on more than 80% of the machines using the CLI, every month from January to October

> A note on these usage numbers: with v12 we moved to a new telemetry collector. Usage from older versions is largely missing from it, so our numbers from November onwards are far too low. That's why the usage figures here only run through October. npm downloads aren't affected.

If you want to see more, we share our stats every month in our [repo Discussions](https://github.com/pnp/cli-microsoft365/discussions/categories/stats?discussions_q=is%3Aopen+category%3AStats+sort%3Adate_created).

## Built by the community, for the community

All of this was only possible thanks to our amazing community. This year 32 people contributed to CLI for Microsoft 365, and for 19 of them it was their very first contribution to the project. Whether you built a new command, fixed a bug, or improved the docs: thank you!

Let's give a round of applause to the following contributors (in alphabetical order):

- [Adam Wójcik](https://github.com/Adam-it)
- [Albert-Jan Schot](https://github.com/appieschot)
- [Alejandro Gispert](https://github.com/AlejandroGispert)
- [Anikesh Thakur](https://github.com/Anikesh348)
- [Antanina Druzhkina](https://github.com/Ateina)
- [Asish Kumar](https://github.com/officialasishkumar)
- [bardrop](https://github.com/bardrop)
- [brianpmccullough](https://github.com/brianpmccullough)
- [Elliot Margot](https://github.com/OwnOptic)
- [Eric Schoeller](https://github.com/eschoeller)
- [Fabian Hutzli](https://github.com/fabianhutzli)
- [Jakub Pitner](https://github.com/JakPit23)
- [Jasey Waegebaert](https://github.com/Jwaegebaert)
- [JP](https://github.com/handcraftedbygod)
- [Kara Walker](https://github.com/hwisprian)
- [Kevin Kaminski](https://github.com/kkaminsk)
- [Martin Macháček](https://github.com/MartinM85)
- [Mathijs Verbeeck](https://github.com/MathijsVerbeeck)
- [Matt Van Horn](https://github.com/mvanhorn)
- [Michał Kornet](https://github.com/mkm17)
- [Milan Holemans](https://github.com/milanholemans)
- [Nabeel Hassan](https://github.com/nabeelbaghoor)
- [Nanddeep Nachan](https://github.com/nanddeepn)
- [Neha Biswas](https://github.com/BiswasNehaa)
- [Nirav Raval](https://github.com/nirav-raval)
- [Sarthak Shreshtha](https://github.com/Sarthak-Shreshtha01)
- [Saurabh Tripathi](https://github.com/Saurabh7019)
- [Smita Nachan](https://github.com/SmitaNachan)
- [Tobias Maestrini](https://github.com/tmaestrini)
- [Toprak](https://github.com/Labu1)
- [Waldek Mastykarz](https://github.com/waldekmastykarz)
- [Zekai (Kai) Zhao](https://github.com/Zekai-Zhao-321)

## See you in 2027!

We're already working on v12.2. If you can't wait, you can try it today by installing the beta version:

```sh
npm install -g @pnp/cli-microsoft365@next
```

Would you like to see your own name in next year's list? Have a look at our [open issues](https://github.com/pnp/cli-microsoft365/issues) and our [contribution guide](https://pnp.github.io/cli-microsoft365/contribute/contributing-guide). We'd love to have you on board.

## Stay Connected!

We value your feedback and are eager to hear from you. If you have any suggestions for improvement or want to engage with our community, you can reach out to us on [GitHub](https://github.com/pnp/cli-microsoft365/issues), [Discord](https://aka.ms/cli-m365/discord), or [Bluesky](https://bsky.app/profile/climicrosoft365.bsky.social). Your input plays a vital role in shaping the future of CLI for Microsoft 365.

## Resources

- [CLI for Microsoft 365 docs](https://pnp.github.io/cli-microsoft365/)
- [CLI for Microsoft 365 GitHub repo](https://github.com/pnp/cli-microsoft365)
- [CLI for Microsoft 365 npm package](https://www.npmjs.com/package/@pnp/cli-microsoft365?activeTab=readme)
- [Microsoft 365 & Power Platform Community](https://pnp.github.io/#home)
- [Join the Microsoft 365 & Power Platform Community Discord Server](https://aka.ms/cli-m365/discord)
- [Join the Microsoft 365 Developer Program](https://developer.microsoft.com/en-us/microsoft-365/dev-program)
