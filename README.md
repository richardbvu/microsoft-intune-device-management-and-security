# Microsoft Intune Device Management And Security Lab

## Overview
This project demonstrates the build, validation, and troubleshooting of a Microsoft Intune environment focused on Windows endpoint management, device security, compliance, application deployment, Windows Update management, RBAC, and delegated administration.

It covers core Intune administration tasks such as pilot user and group scoping, Microsoft Entra joined device enrollment, MDM scope validation, configuration policy deployment, endpoint security policy deployment, compliance policy creation, Conditional Access report-only testing, Microsoft Store app deployment, Windows Update ring management, and scoped Help Desk Operator administration through Intune RBAC.

The lab reflects common IT support, help desk, endpoint administration, and junior cloud support scenarios, including enrolling and validating a managed Windows device, troubleshooting MDM enrollment prerequisites, validating app and policy deployment, reviewing compliance and Conditional Access behavior, troubleshooting update ring reporting delays, and enforcing least-privilege administrative access for a delegated support user.

All configurations and findings were validated through portal-based management, endpoint-side testing, controlled break/fix scenarios, user-side validation, and documented troubleshooting evidence. The project follows an evidence-first approach, with build validation, troubleshooting scenarios, ticket write-ups, runbooks, and interview-ready documentation aligned to real IT support and endpoint operations workflows.

## Work Performed
- Created pilot users and Intune scoping groups for user-targeted and device-targeted policy assignments  
- Built and enrolled a Windows 11 pilot device named `INTUNE-WIN-01` using Microsoft Entra join and Intune MDM enrollment  
- Configured MDM user scope and validated Intune enrollment from both the Intune admin center and Windows client views  
- Created an Intune Settings Catalog policy to manage Microsoft Edge homepage behavior  
- Troubleshot Microsoft Edge homepage behavior caused by incomplete related homepage policy settings  
- Created an Endpoint security firewall policy requiring Domain, Private, and Public firewall profiles  
- Created a Windows compliance policy requiring firewall protection and validated device compliance state  
- Created a Conditional Access policy requiring a compliant device for Office 365 access and tested it safely in Report-only mode  
- Created a temporary noncompliance scenario to validate Conditional Access reporting and remediation behavior  
- Deployed Company Portal as a Microsoft Store app through Intune and validated successful installation on the pilot endpoint  
- Created a Windows Update ring for pilot devices and validated update policy presence from the endpoint  
- Troubleshot an Intune update ring reporting mismatch where settings initially showed errors before endpoint policy state and portal reporting refreshed  
- Created a delegated Intune helpdesk operator group and assigned the built-in Help Desk Operator role  
- Scoped delegated administration to pilot devices using Intune RBAC and validated least-privilege behavior  
- Built troubleshooting evidence, ticket write-ups, runbooks, skills summaries, resume bullets, and interview stories from real lab scenarios  

## Start Here
Recommended files and folders to review first:

- [04-Ticket-Pack](./04-Ticket-Pack/)
- [03-Runbook](./03-Runbook/)
- [05-Resume-and-Interview](./05-Resume-and-Interview/)

## Skills Demonstrated
- Microsoft Intune endpoint administration  
- Microsoft Entra joined device validation  
- Windows 11 endpoint management  
- MDM enrollment and MDM user scope configuration  
- Intune group-based assignment targeting  
- User-targeted and device-targeted policy deployment  
- Settings Catalog configuration policy deployment  
- Endpoint security firewall policy deployment  
- Windows compliance policy configuration  
- Conditional Access report-only testing and sign-in behavior review  
- Microsoft Store app deployment through Intune  
- App install status validation from Intune and endpoint views  
- Windows Update ring creation and troubleshooting  
- Endpoint-side configured update policy validation  
- Intune RBAC role assignment and scoped delegated administration  
- Least-privilege access validation using the Help Desk Operator role  
- Portal-side and endpoint-side troubleshooting methodology  
- Ticket, runbook, and interview story documentation  

## Project Structure
- [00-Project-Summary](./00-Project-Summary/) - overview, skills proven, and project summary files  
- [01-Build-Evidence](./01-Build-Evidence/) - healthy-state build validation screenshots and notes  
- [02-Troubleshooting-Evidence](./02-Troubleshooting-Evidence/) - raw troubleshooting screenshots, observations, and break/fix evidence  
- [03-Runbook](./03-Runbook/) - reusable troubleshooting procedures  
- [04-Ticket-Pack](./04-Ticket-Pack/) - polished support-style ticket write-ups  
- [05-Resume-and-Interview](./05-Resume-and-Interview/) - resume bullets, interview stories, and job-search packaging  