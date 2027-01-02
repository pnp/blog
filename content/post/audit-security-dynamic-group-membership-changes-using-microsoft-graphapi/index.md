---
title: "Audit Security Dynamic Group Membership Changes using Microsoft Graph API"
date: 2027-01-02T11:27:00+05:30
author: "Sujin Nelladath"
githubname: nelladath
categories: ["Community post"]
images:
- images/entraDynamicGroup-audit.png
tags: ["PowerShell", "Microsoft Graph API", "Graph SDK", "Microsoft 365"]
type: "regular"
---

## Introduction

Tracking dynamic security group membership changes is essential when you rely on automated access rules in Microsoft Entra ID. By assigning dynamic groups, directory administrators and resource owners can apply consistent permissions across users and devices without manually updating rosters. Even better, you can delegate day-to-day oversight to trusted department leads or help desk staff, reducing administrative bottlenecks while keeping access aligned with role-based policies.

However, delegation and automation can make it harder to see exactly who gained or lost access—and why. That is where auditing dynamic group membership changes with the Microsoft Graph API comes in. By querying Entra ID audit logs programmatically, you can monitor rule modifications, track automated membership shifts, and build reliable reporting workflows to keep your environment secure and compliant.

## Why You Actually Need to Audit Groups in Intune and Entra ID

In Intune and Microsoft Entra ID, groups run the show. They decide who gets what app, which device pulls a security policy, and who can access sensitive resources. When something breaks or a user unexpectedly gets access, the very first question is always the same: what changed? If you aren't auditing group activity, you're just guessing—trying to piece together who made an edit, when a device moved, or why a policy suddenly stopped applying.

This matters even more with dynamic groups. Because they update on their own based on rules, memberships shift constantly without an admin lifting a finger. Pulling audit logs through Microsoft Graph API lets you double-check that your dynamic queries are actually doing what you think they are—so a typo in a rule doesn't quietly throw off your Intune targeting.

Keeping a paper trail isn't just about checking a compliance box. It helps you catch mistakes before they turn into tickets, spot unauthorized changes fast, and let help desk staff or resource owners manage their own groups without you losing sleep over what happens in the background


## Know more about Auditing in Intune and Entra

Auditing in Intune and Entra ID covers a lot of ground—from who is in a group to whether a device is actually checking in safely. Rather than dumping everything into a single view, it helps to break it down into five areas. Group membership auditing tracks adds, removes, timestamps, and who made the change across your dynamic and security groups in Entra ID, making it the first place you look to validate Intune targeting, stay compliant, and catch unauthorized edits. Device auditing focuses on Intune-managed endpoints themselves—tracking enrollment events, compliance shifts, and configuration assignments so you can follow a device's lifecycle and troubleshoot enrollment hiccups. 

Policy and configuration auditing records every assignment, edit, and deployment success or failure across your profiles, helping you figure out who tweaked a setting, verify rollouts, and fix failed pushes. On the software side, application auditing watches install and uninstall events, assignment changes, and app protection policy updates to make sure the right apps land on the right devices and nothing looks out of place. Finally, access and sign-in auditing pulls together Entra ID sign-ins, MFA prompts, Conditional Access evaluations, and risky sign-in flags so you can verify who is getting in and catch unusual access patterns early.

## PowerShell Script to Audit Security Dynamic Group Membership Changes

Let’s automate the Audit of Security Dynamic Group Membership Changes using Microsoft Graph API and PowerShell. 

Remember, you must install the Microsoft Graph module before running this automation, and open PowerShell ISE or Visual Studio Code as an Administrator.

```powershell

# Connect to Microsoft Graph
##########################################################################

#AuditDynamicGroup.ps1

#Author: Sujin Nelladath

#LinkedIn : https://www.linkedin.com/in/sujin-nelladath-8911968a/

############################################################################


param(

    [Parameter(Mandatory)]
    [string]$GroupName,
    [string]$ExportCsv
)

# Make sure the Graph module is available
if (-not (Get-Module -ListAvailable Microsoft.Graph.Authentication)) 

{
    Install-Module Microsoft.Graph.Authentication -Scope CurrentUser -Force
}

Import-Module Microsoft.Graph.Authentication

Connect-MgGraph -Scopes "Group.Read.All","GroupMember.Read.All" -NoWelcome

# Find the group by display name
$uri = "https://graph.microsoft.com/v1.0/groups?`$filter=displayName eq '$GroupName'&`$select=id,displayName,membershipRule"

$result = Invoke-MgGraphRequest -Method GET -Uri $uri 

if (-not $result.value) 
{
    Write-Error "Could not find a group named '$GroupName'" 
    return
}

$group = $result.value[0]
Write-Host "Group : $($group.displayName) ($($group.id))" -ForegroundColor Green
Write-Host "Rule  : $($group.membershipRule)" -ForegroundColor Green

# Get membership rule processing status
$statusUri = "https://graph.microsoft.com/beta/groups/$($group.id)?`$select=membershipRuleProcessingStatus"
$data = Invoke-MgGraphRequest -Method GET -Uri $statusUri 
$s = $data.membershipRuleProcessingStatus

$result = [PSCustomObject]@{
    GroupName             = $group.displayName
    GroupId               = $group.id
    Status                = if ($s.status) { $s.status } else { 'N/A' }
    StatusDetails         = if ($s.statusDetails) { $s.statusDetails } else { 'N/A' }
    LastMembershipUpdated = if ($s.lastMembershipUpdated) { $s.lastMembershipUpdated } else { 'N/A' }
    RuleEvaluationStatus  = if ($s.membershipRuleEvaluationStatus) { $s.membershipRuleEvaluationStatus } else { 'N/A' }
    CheckedAt             = (Get-Date -Format 'yyyy-MM-dd HH:mm:ss')
}

$result | Format-List

if ($ExportCsv) 

{
    $result | Export-Csv -Path $ExportCsv -NoTypeInformation -Encoding UTF8
    Write-Host "Saved to $ExportCsv"
}

```

![entraDynamicGroup-audit-02.png](images/entraDynamicGroup-audit-02.png)



## Conclusion

Dynamic security groups make life much easier in Microsoft Entra ID and Intune, but automation only works well when you can actually see what it's doing behind the scenes. Without regular auditing, a small rule tweak or an unexpected membership shift can quickly turn into a broken deployment or an access issue you didn't see coming.

By pairing Entra ID audit logs with a few targeted Microsoft Graph API queries, you take the guesswork out of the equation. You get a clear record of every change, keep your Intune targeting accurate, and give your help desk or resource owners the freedom to manage their groups without losing oversight. Set up a simple reporting script or schedule once, and you'll save yourself hours of troubleshooting the next time someone asks, "Why did this user get that app?"

Happy
Learning!
