---
title: CLI for Microsoft 365 v12.1
date: 2026-11-02T01:00:00.000Z
author: Jasey Waegebaert
githubname: jwaegebaert
categories:
  - CLI for Microsoft 365
images:
  - images/banner-cli-m365.png
tags:
  - Microsoft 365
  - SharePoint
  - SharePoint Framework
  - SPFx
type: popular
---

CLI for Microsoft 365 v12.1 builds on the latest major release with improvements across SharePoint, Entra, Viva, and SPFx. This release continues the migration to Zod schema validation, makes it easier to follow least-privilege practices, and brings support for the latest SPFx v1.24 release. [CLI for Microsoft 365](https://aka.ms/cli-m365) remains the cross-platform tool you rely on to manage your Microsoft 365 tenant and SharePoint Framework projects.

> Explore the [release notes](https://pnp.github.io/cli-microsoft365/beta/about/release-notes/#v1210) to see every detail that landed in v12.1.

## What's changed

### SharePoint Framework v1.24.2 support

SPFx keeps moving forward, and your CLI tooling should keep pace. With v12.1, the SPFx commands in CLI for Microsoft 365 support SPFx v1.24.2 ([#7708](https://github.com/pnp/cli-microsoft365/issues/7708)), helping you bring your projects up to date and check that your development environment is ready.

The SPFx v1.24 release introduced Copilot UX components into general availability, updated the React runtime to React 18.3.1, and added support for Node.js 24 and 26. If you’re upgrading a React-based solution, remember to look beyond package updates and test it in every host where it runs.

To get step-by-step guidance on upgrading your project to SPFx v1.24.2, run this command from the root of your project:

```sh
m365 spfx project upgrade --toVersion 1.24.2 --output md > "upgrade-report.md"
```

Before you start developing with the new version, check that your local environment is ready:

```sh
m365 spfx doctor --spfxVersion 1.24.2 --output text
```

For additional options and response details, see [spfx project upgrade](https://pnp.github.io/cli-microsoft365/cmd/spfx/project/project-upgrade/) and [spfx doctor](https://pnp.github.io/cli-microsoft365/cmd/spfx/spfx-doctor/).

### Continued migration to Zod schema validation

We’re continuing to move commands to Zod-based schema validation, bringing more consistent option validation and clearer errors when something is off. In this release, the migration covers `spo group` ([#7329](https://github.com/pnp/cli-microsoft365/issues/7329)), `spo propertybag` and `spo roledefinition` ([#7337](https://github.com/pnp/cli-microsoft365/issues/7337)), and `spo eventreceiver` and `spo externaluser` ([#7325](https://github.com/pnp/cli-microsoft365/issues/7325)).

We’ve also migrated `spo folder` ([#7328](https://github.com/pnp/cli-microsoft365/issues/7328)), `spo file` ([#7327](https://github.com/pnp/cli-microsoft365/issues/7327)), and `spo page` ([#7336](https://github.com/pnp/cli-microsoft365/issues/7336)) commands, along with SPFx ([#7318](https://github.com/pnp/cli-microsoft365/issues/7318)), Viva ([#7358](https://github.com/pnp/cli-microsoft365/issues/7358)), and `entra app` commands ([#6890](https://github.com/pnp/cli-microsoft365/issues/6890)).

### More guidance for least-privilege permissions

You can now find minimal-permission guidance for `spo listitem record` commands ([#7486](https://github.com/pnp/cli-microsoft365/issues/7486)), `spo listitem` commands ([#7488](https://github.com/pnp/cli-microsoft365/issues/7488)), and related `spo listitem` commands ([#7487](https://github.com/pnp/cli-microsoft365/issues/7487)). We’ve also added this guidance for Viva Engage community commands ([#7536](https://github.com/pnp/cli-microsoft365/issues/7536)), making it easier to grant your app registrations only the access they need.

### Fixed CSV parsing in SharePoint list item commands

CSV parsing has been fixed in [`spo listitem batch add`](https://pnp.github.io/cli-microsoft365/beta/cmd/spo/listitem/listitem-batch-add), [`spo listitem batch remove`](https://pnp.github.io/cli-microsoft365/beta/cmd/spo/listitem/listitem-batch-remove), and [`spo listitem batch set`](https://pnp.github.io/cli-microsoft365/beta/cmd/spo/listitem/listitem-batch-set) ([#7693](https://github.com/pnp/cli-microsoft365/issues/7693)). Batch operations can now process CSV input as expected.

### More useful results from `spo user get`

The [`spo user get`](https://pnp.github.io/cli-microsoft365/beta/cmd/spo/user/user-get) command now returns the Microsoft Entra object ID for the retrieved SharePoint user ([#7696](https://github.com/pnp/cli-microsoft365/issues/7696)). This gives you another useful identifier when connecting SharePoint user information with Microsoft Entra.

### Improved command input and escaping

We’ve relaxed GUID validation for Microsoft 365 entity IDs in command options ([#7678](https://github.com/pnp/cli-microsoft365/issues/7678)), so valid entity IDs are less likely to be rejected by overly strict validation.

We also fixed double escaping of apostrophes in [`teams chat get`](https://pnp.github.io/cli-microsoft365/beta/cmd/teams/chat/chat-get), [`entra m365group recyclebinitem list`](https://pnp.github.io/cli-microsoft365/beta/cmd/entra/m365group/m365group-recyclebinitem-list), and [`spo page add`](https://pnp.github.io/cli-microsoft365/beta/cmd/spo/page/page-add) ([#7706](https://github.com/pnp/cli-microsoft365/issues/7706)). Names and text containing apostrophes are now handled as intended.

## Keep the momentum going

Every improvement in this release is driven by real-world usage and community input. If you want to help shape the next version, browse the open ["help wanted" issues](https://github.com/pnp/cli-microsoft365/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) or share your ideas on Discord.

## Contributors

We want to extend our heartfelt appreciation to the incredible individuals who have made this release possible. Without their valuable contributions and dedication, CLI for Microsoft 365 wouldn't be where it is today. Let's give a round of applause to the following contributors (in alphabetical order):

- [Adam Wójcik](https://github.com/Adam-it)
- [bardrop](https://github.com/bardrop)
- [Martin Machacek](https://github.com/MartinM85)
- [Milan Holemans](https://github.com/milanholemans)
- [Nabeel Hassan](https://github.com/nabeelbaghoor)
- [Nanddeep Nachan](https://github.com/nanddeepn)
- [Neha Biswas](https://github.com/BiswasNehaa)
- [Waldek Mastykarz](https://github.com/waldekmastykarz)

A special welcome to Anikesh, Elliot, Fabian, Kevin, and Sarthak, who made their first contributions to CLI for Microsoft 365 in this release. We're thrilled to have you on board!

### High fives

We would like to give a big shout-out and high-fives to the amazing individuals who have shared their invaluable feedback and ideas for improving CLI for Microsoft 365. We greatly appreciate your engagement and contribution to the growth of our platform. Let's celebrate the following users (in alphabetical order) for taking the time to share their insights:

- [Elliot Margot](https://github.com/OwnOptic)

Thank you for making CLI for Microsoft 365 better for everyone!

## Get started today!

Experience the power of CLI for Microsoft 365 by getting the latest release from npm:

```bash
npm i -g @pnp/cli-microsoft365
```

Alternatively, you can access the latest release from Docker:

```bash
docker run --rm -it m365pnp/cli-microsoft365:latest
```

## Need more information?

For additional guidance on getting started or to explore detailed information about commands, architecture, or the project itself, visit [aka.ms/cli-m365](https://aka.ms/cli-m365).

## Stay connected!

We value your feedback and are eager to hear from you. If you have any suggestions for improvement or want to engage with our community, you can reach out to us on [GitHub](https://github.com/pnp/cli-microsoft365/issues), [Discord](https://aka.ms/cli-m365/discord) or [Bluesky](https://bsky.app/profile/climicrosoft365.bsky.social). Don't hesitate to connect with us. Your input plays a vital role in shaping the future of CLI for Microsoft 365.
