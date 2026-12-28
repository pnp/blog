---
title: "The Microsoft Entra ID Setup Most Small IT Teams Get Wrong"
date: 2026-12-28T13:35:00+02:00
author: "Hisham Ahmed"
githubname: africabiznshub-ship-it
categories: ["Community post"]
images:
- images/cover.jpg
tags: []
type: "regular"
---

When a small company connects its tenant to intranet software, the failures cluster. It is rarely a broken product. It is almost always the same eight or nine decisions in the Entra ID app registration, made once by someone in a hurry, then inherited by everyone after them.

## 1. Registering the app as multi-tenant

The registration wizard asks who can use the application, and multi-tenant sounds more flexible. It is not more flexible for an intranet that only serves your own staff. It means accounts from any Microsoft tenant can be sent to your sign-in endpoint, and you now rely entirely on your application code to reject them.

Pick single tenant, the option that limits sign-in to accounts in your organisational directory. Microsoft's own guidance recommends single tenant for most applications. If you later need partners, add them as guests in your tenant, which is the model your Conditional Access policies already understand.

## 2. Using delegated permissions for an unattended job

Delegated permissions act as the signed-in user. That is correct for a page that reads the current user's own profile. It is wrong for a nightly directory sync, because at 2am there is no signed-in user.

A background sync needs application permissions, granted with admin consent: User.Read.All to read the directory, Directory.Read.All where you need groups and roles. If you find yourself storing a staff member's password so the sync can log in as them, the permissions model is telling you that you chose the wrong type.

## 3. Forgetting admin consent

Application permissions need tenant-wide consent from an administrator. Without it, everything works in your test tenant where you clicked through the prompt as a global admin, and fails in the customer tenant with an error about insufficient privileges.

Grant consent once, deliberately, and record who did it and when. That record is the difference between a five minute fix and a two day investigation.

## 4. Letting the client secret expire in silence

Client secrets have a maximum lifetime of twenty four months in Entra ID, and Microsoft recommends keeping them under twelve. Nothing warns you before they expire. The app simply stops authenticating, usually on a Friday.

Two habits prevent this. Put the expiry date in the calendar with a reminder a month ahead, and use a certificate instead of a secret where the platform allows it. Store the secret in a vault, not a configuration file that ends up in a repository.

## 5. Mismatching the redirect URI

The redirect URI in the app registration must match the one your application sends, character for character. A trailing slash breaks it. http instead of https breaks it. Adding www to the domain breaks it. The error is AADSTS50011, and it tells you exactly which URI was sent and which are registered, so read it instead of guessing.

Register every address the intranet will be reached at, including the staging site.

## 6. Giving SharePoint access to the whole tenant

Sites.Read.All lets the application read every SharePoint site in the tenant. For an intranet that needs two document libraries, that is a large blast radius for a small requirement.

Sites.Selected is the better default. The application gets access to no sites at all until an administrator grants it permission on a specific site, one at a time. It is more work at setup and much less work during an incident.

## 7. Not mapping Entra groups to intranet roles

If every signed-in employee sees every page, you have built a public website with a login. Decide which groups see HR pages, which see the leadership dashboard, and which see the contractor noticeboard, then map those groups to roles in the application.

Do this before launch, because retrofitting permissions onto content that already exists is how you end up with a folder called "old HR stuff, do not use".

## 8. Testing only with the global admin account

The global admin can see everything, so every permission mistake looks fine. Create a test user with a normal licence, put them in a normal group, and sign in as them. Then test a contractor and a user with no group membership.

## 9. Assuming Conditional Access covers the app

Conditional Access policies apply to users signing in. An application using client credentials does not sign in as a user and is not stopped by a policy that requires MFA. If your security model depends on MFA, make sure the automated paths are covered by separate controls, and that service accounts are not quietly excluded from every policy.

## A short checklist

Single tenant. Application permissions where the job is unattended. Admin consent recorded. Secret or certificate with a tracked expiry. Every redirect URI registered. Sites.Selected rather than tenant-wide SharePoint access. Groups mapped to roles. Tests with ordinary accounts. Automation covered by policy.

Nine items, one afternoon.

I wrote the connection flow for the plugin I build, IntranetOS, at intranetos.com, and the checklist above is the one I run before handing a tenant back to its owner. Run it on your own tenant even if you never install anything of mine.

---

Hisham Ahmed builds intranets and small business software in Hurghada, Egypt. He is the developer of IntranetOS, a Microsoft 365 intranet plugin for WordPress.
