---
title: "Setting Up a Microsoft 365 Development Environment for Copilot Studio: A Practical Guide"
date: 2026-12-08T00:00:00-03:00
author: "Maycon de Novaes Batista"
githubname: mnbatista
categories: ["Community post"]
images:
  - images/thumbnail.png
tags: ["Microsoft 365", "Copilot Studio", "Power Platform", "Developer Program"]
type: "regular"
draft: false
---

Getting started with Microsoft Copilot Studio involves more than simply opening the platform and creating an agent.

Before building solutions, developers need to understand how Microsoft 365 tenants, Power Platform environments, licensing, and permissions work together.

This becomes especially important when developing agents that integrate with SharePoint Online, Microsoft Teams, Microsoft Graph, and other Microsoft 365 services.

With the recent changes to the Microsoft 365 Developer Program, I decided to document the environment setup process and share a practical guide with the developer community.

## Why Development Environment Setup Matters

When building solutions with Microsoft Copilot Studio, developers may need access to different Microsoft services.

Depending on the scenario, these can include:

- **Microsoft Entra ID:** Identity and authentication.
- **SharePoint Online:** Documents, lists, and knowledge sources.
- **Microsoft Teams:** Collaboration and supported agent experiences.
- **Microsoft Graph:** Integration with Microsoft 365 services.
- **Power Platform:** Environments, connectors, and automation.
- **Microsoft Dataverse:** Data storage and platform capabilities.
- **Microsoft Copilot Studio:** Creating and managing AI agents.

However, having access to one service does not automatically mean that all the others are available.

For example, a Microsoft 365 E5 Developer Sandbox does not automatically include every Copilot Studio capability.

Understanding these requirements before starting development can save time and prevent configuration issues.

## Understanding the Microsoft 365 Developer Program

The Microsoft 365 Developer Program provides tools, documentation, and resources for developers building solutions across Microsoft 365.

Eligible members can also provision a Microsoft 365 E5 Developer Sandbox for development and testing.

In November 2026, Microsoft announced important updates to the program, including:

- A new developer sandbox provisioning experience.
- Billing account verification.
- Optional Microsoft 365 Copilot add-ons.
- Optional Copilot Credits.
- Retirement of legacy developer sandboxes.

The E5 Developer Sandbox remains free for eligible developers. However, joining the Developer Program does not automatically guarantee sandbox eligibility.

Developers using legacy sandboxes should also review their subscriptions and plan how to preserve important resources before expiration.

These changes make it especially important to understand the available development environment options.

For more details, see the [official Microsoft announcement](https://devblogs.microsoft.com/microsoft365dev/microsoft-365-developer-program-updates-new-sandbox-options-and-retirement-of-legacy-sandboxes/).

## Choosing the Right Development Environment

One important consideration is that **there is no single development environment setup that works for everyone**.

The best option depends on the services, integrations, and capabilities required by your solution.

| Option | When to consider it |
|---|---|
| Microsoft 365 E5 Developer Sandbox | Developing and testing Microsoft 365 integrations |
| Existing Microsoft 365 tenant | Using an available tenant with appropriate services |
| Power Platform development environment | Building and testing Power Platform solutions |
| Copilot Studio trial | Learning and evaluating agent development |
| Organizational development environment | Working within an approved enterprise environment |

For example, developers building agents that use SharePoint Online as a knowledge source may need access to an appropriate Microsoft 365 tenant, SharePoint content, and the required Copilot Studio capabilities.

On the other hand, someone learning the basics of agent creation may be able to start with an eligible Copilot Studio trial and a suitable Power Platform environment.

The important thing is to understand the requirements before choosing an environment.

## A Practical Open-Source Guide

To make this process easier, I created an open-source GitHub repository:

**Microsoft Copilot Studio: Development Environment Setup Guide**

The guide provides practical instructions for preparing and validating Microsoft 365 development environments.

It covers:

1. **Prerequisites:** Accounts, tenants, permissions, and licensing.
2. **Microsoft 365 Developer Program:** Registration and sandbox eligibility.
3. **Developer Sandbox:** Provisioning and configuration considerations.
4. **Power Platform:** Selecting and preparing development environments.
5. **Copilot Studio:** Access, configuration, and basic agent testing.
6. **Environment Validation:** Checking whether the environment is ready.
7. **Troubleshooting:** Common setup issues and possible solutions.
8. **Frequently Asked Questions:** Quick answers to common questions.

The repository also includes guidance for developers preparing for the retirement of legacy Microsoft 365 Developer Sandboxes.

The documentation uses step-by-step instructions, screenshots, checklists, and references to official Microsoft resources.

The goal is simple: **help developers spend less time preparing their environments and more time building solutions.**

### Explore the Guide

[Microsoft Copilot Studio Development Environment Setup Guide](https://github.com/mnbatista/copilot-studio-environment-setup)

The repository is publicly available on GitHub and open to feedback and contributions.

## Validating Your Development Environment

Preparing an environment is only the first step.

Before starting a development project, it is important to verify that the required services are accessible and working as expected.

For Copilot Studio, a basic validation might include:

1. Signing in with the correct organizational account.
2. Selecting the intended Power Platform environment.
3. Confirming the required permissions and licensing.
4. Creating a simple test agent.
5. Testing a conversation.
6. Confirming that the agent can be saved and reopened.

These checks help identify configuration problems before more complex integrations are introduced.

For scenarios involving SharePoint, Microsoft Graph, or Power Automate, additional validation may be necessary.

The repository includes a dedicated environment validation guide to help developers perform these checks.

## What's Next?

This is an evolving community project.

I plan to continue improving the documentation as I explore different development scenarios and Microsoft platform updates.

Future improvements may include:

- Additional screenshots and practical examples.
- PowerShell automation samples.
- More environment validation procedures.
- Troubleshooting tips based on real scenarios.
- Additional guidance for Microsoft 365 integrations.

The objective is to keep the guide practical, accessible, and useful for developers with different levels of experience.

## Sharing Is Caring

One of the things I appreciate most about the Microsoft 365 & Power Platform Community is the opportunity to learn from others and share practical knowledge.

I created this guide to share what I have learned and hopefully make the environment setup process easier for other developers.

If you are preparing a Microsoft 365 development environment, exploring Copilot Studio, or helping others get started, I hope you find it useful.

**Feedback, suggestions, and contributions are always welcome!**

**GitHub:** [Copilot Studio Environment Setup](https://github.com/mnbatista/copilot-studio-environment-setup)

**Author:** Maycon de Novaes Batista

**LinkedIn:** [Connect with me](https://www.linkedin.com/in/maycon-novaes/)