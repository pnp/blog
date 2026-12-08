---
title: "Use Graph API to Reclaim Microsoft 365 Licence of Disabled Users"
date: 2026-12-08T11:09:00+05:30
author: "Sujin Nelladath"
githubname: nelladath
categories: ["Community post"]
images:
- images/reclaim365-licenses-02.png
tags: ["PowerShell", "Microsoft Graph API", "Graph SDK", "Microsoft 365"]
type: "regular"
---

## Introduction

Automation is quickly becoming a must-have skill for every Microsoft 365 professional. Microsoft Graph API Automation to Reclaim the Microsoft 365 License of Disabled Users! This article explains how to automate the process of reclaiming Microsoft 365 licenses from disabled users. License management is a critical aspect of maintaining cost efficiency and compliance in any organisation.

An API (Application Programming Interface) is a set of rules and protocols that allows software to communicate with each other and exchange data.In this article, we’ll explore how to use Graph API to Reclaim Microsoft 365 Licence of Disabled Users.

## Understanding Microsoft 365 Licensing

A Microsoft 365 license is a subscription that provides access to Microsoft's productivity applications, cloud-based services, collaboration tools, and security capabilities, depending on the selected plan. Unlike traditional software purchases, Microsoft 365 follows a monthly or annual subscription model, allowing users to receive ongoing updates, new features, and improvements.

Microsoft offers several licensing options to meet the needs of individuals, businesses, and large organizations. Microsoft 365 Personal and Family plans are designed for individual users and households, while Business Basic, Business Standard, and Business Premium cater to small and medium-sized organizations, offering productivity, collaboration, and varying levels of security capabilities.

For larger organizations, Microsoft 365 Enterprise plans, including E3, E5, and F3, provide capabilities tailored to enterprise requirements, such as advanced security, compliance, and identity management. Similarly, Microsoft 365 Education plans, including A1, A3, and A5, support educational institutions with tools for teaching, learning, and collaboration.

Microsoft also offers standalone subscriptions, such as Microsoft 365 Apps for business, for organizations that primarily need Office productivity applications without the broader range of services included in other Microsoft 365 plans.


## Simplifying Microsoft 365 License Management Through Automation

Automation plays an important role in making Microsoft 365 license management more efficient, accurate, and cost-effective. In many organizations, administrators still spend considerable time identifying disabled or inactive user accounts, reviewing license assignments, and manually removing licenses that are no longer required. As the number of users grows, these tasks become increasingly difficult to manage and can lead to unnecessary license consumption.

By introducing automation, organizations can simplify the entire license management process. Using tools such as Microsoft Graph API and PowerShell, administrators can identify disabled accounts, review their assigned licenses, and reclaim unused licenses based on predefined organizational policies. These processes can also be scheduled to run regularly, reducing manual intervention and helping ensure that license assignments remain accurate and up to date.

Beyond improving administrative efficiency, automation can contribute significantly to license optimization and cost management. Microsoft 365 licenses represent an ongoing investment, and licenses assigned to users who no longer require them can reduce the availability of subscriptions for other employees. Automating license reclamation helps organizations make better use of their existing license allocations and potentially avoid unnecessary purchases.

## Get Licensed Users from Entra Using PowerShell

Before reclaiming Microsoft 365 licenses from disabled users, let’s first retrieve all licensed users from Entra using PowerShell. This code is not part of the main project; I’m only using it to identify which users have licenses assigned.

```powershell
# Connect to Microsoft Graph
Connect-MgGraph -Scopes "User.Read.All"

$licensedUsers = Get-MgUser -Filter 'assignedLicenses/$count ne 0' `
    -ConsistencyLevel eventual -CountVariable licensedUserCount -All `
    -Select UserPrincipalName,DisplayName,AssignedLicenses
$licensedUsers n
```

![reclaim365-licenses-01.png](images/reclaim365-licenses-01.png)


## Microsoft Graph Permissions Required for License Reclamation

Before automating the process of reclaiming Microsoft 365 licenses from disabled user accounts, it is important to ensure that the necessary Microsoft Graph permissions are configured. These permissions allow the automation to identify disabled users, retrieve license information, and remove licenses that are no longer required. For example, User.ReadWrite.All provides broad access to manage user accounts, while Organization.Read.All allows applications to retrieve organizational information, including available subscriptions.

However, Microsoft recommends using LicenseAssignment.ReadWrite.All for license assignment and removal, as it provides more targeted permissions. Similarly, LicenseAssignment.Read.All can be used to retrieve subscribed license information. Following the principle of least privilege helps organizations automate license management while minimizing unnecessary access to sensitive tenant resources


## Automation to Reclaim the Microsoft 365 License of Disabled Users

You have learned about the permissions required to automate the process of reclaiming Microsoft 365 licenses from disabled users. Now it’s time to dive into the automation. Remember, you must install the Microsoft Graph module before running this automation, and open PowerShell ISE or Visual Studio Code as an Administrator.

```powershell
# Connect to Microsoft Graph
Connect-Graph -Scopes User.ReadWrite.All, Organization.Read.All

#Get Licensed Disabled users


$licensedDisabledUsers = Get-MgUser -Filter 'assignedLicenses/$count ne 0 and accountEnabled eq false' `
    -ConsistencyLevel eventual -CountVariable licensedUserCount -All `
    -Select UserPrincipalName,DisplayName,AssignedLicenses

#Remove license

foreach($user in $licensedDisabledUsers)

{
    Write-Host "`nProcessing user: $($user.DisplayName) ($($user.UserPrincipalName))" -ForegroundColor Cyan

    $licensesToRemove = $user.AssignedLicenses | Select-object -ExpandProperty SkuId
        
    $user = Set-MgUserLicense -UserId $user.UserPrincipalName -RemoveLicenses $licensesToRemove -AddLicenses @{} 

}
```


![reclaim365-licenses-01.png](images/reclaim365-licenses-02.png)


## Conclusion

Managing Microsoft 365 licenses efficiently is not just about assigning licenses to users. It's also about ensuring that those licenses are being used effectively. As organizations grow, manually tracking disabled accounts and reclaiming unused licenses can become time-consuming and challenging.

By leveraging Microsoft Graph API and PowerShell, administrators can automate license reclamation, reduce manual effort, and improve license utilization. This approach helps organizations maintain better control over their Microsoft 365 subscriptions while potentially reducing unnecessary licensing costs.

Happy
Learning!
