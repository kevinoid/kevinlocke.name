---
layout: post
date: 2026-12-08 14:21:11-07:00
title: Running Silverlight in Edge on Windows 11
description: >-
  Steps to run Microsoft Silverlight using Internet Explorer Mode in Microsoft
  Edge on Windows 10 and 11.
tags: [ sysadmin ]
---

Running legacy [Microsoft
Silverlight](https://en.wikipedia.org/wiki/Microsoft_Silverlight) web
applications has become increasingly difficult.  This post documents the
current steps I use on Windows 11.

<!--more-->

First, a note of warning:  Microsoft Silverlight is **insecure**.  It has been
unsupported for several years and likely has exploitable bugs.  Only enable it
for sites which are fully trusted, with secured connections, in
low-risk environments (e.g. isolated virtual machines).


## Install Silverlight

The final version of Microsoft Silverlight was 5.1.50918.0
([KB4481252](https://support.microsoft.com/en-us/servicing/developer/silverlight/update/2020/04/update-for-silverlight-datetime-calculations-to-handle-new-japanese-eras)).
Unfortunately, it is no longer available in the [Microsoft Update
Catalog](https://www.catalog.update.microsoft.com/Search.aspx?q=KB4481252) or
in [Download
Center](https://www.microsoft.com/download/details.aspx?familyid=c79bb6fe-b900-4cd4-a05e-f9380758c279).
Fortunately, the download was archived by the [Wayback
Machine](https://web.archive.org):

- [Update for Microsoft Silverlight (KB4481252)](https://web.archive.org/web/20210506064304/https://www.microsoft.com/en-us/Download/details.aspx?id=57768)
  - [50918.00\Silverlight.exe](https://web.archive.org/web/20211012234819/https://download.microsoft.com/download/D/D/F/DDF23DF4-0186-495D-AA35-C93569204409/50918.00/Silverlight.exe)
  - [50918.00\Silverlight_x64.exe](https://web.archive.org/web/20211013031912/https://download.microsoft.com/download/D/D/F/DDF23DF4-0186-495D-AA35-C93569204409/50918.00/Silverlight_x64.exe)

<!--
[Update for Microsoft Silverlight
(KB2961137)](https://www.microsoft.com/en-gb/download/details.aspx?id=42533)
for macOS is still available.
-->

Download and run
[50918.00\Silverlight_x64.exe](https://download.microsoft.com/download/D/D/F/DDF23DF4-0186-495D-AA35-C93569204409/50918.00/Silverlight_x64.exe)
(64-bit version) and/or
[50918.00\Silverlight.exe](https://download.microsoft.com/download/D/D/F/DDF23DF4-0186-495D-AA35-C93569204409/50918.00/Silverlight.exe)
(32-bit version).


## Enable Internet Explorer Mode

Microsoft created [Internet Explorer
Mode](https://support.microsoft.com/edge/internet-explorer-mode-in-microsoft-edge)
for sites which require functionality from Internet Explorer which is not
present in Edge.  Following the steps on that page will enable IE Mode, which
is necessary for Silverlight, and configure a site to load in IE Mode
*temporarily*.


### Policies

[Microsoft Edge policy
settings](https://learn.microsoft.com/deployedge/configure-microsoft-edge)
can be applied to permanently display certain sites in IE Mode using the
following steps:

1. Create an Enterprise Site List using the [Enterprise Site List
   Manager](https://learn.microsoft.com/deployedge/edge-ie-mode-site-list-manager)
   (`edge://compat/SiteListManager`) in Microsoft Edge and save it to a
   permanent location (e.g. `C:\ProgramData\sites.xml`).

   Alternatively, edit and save the following example Site List:
   ```xml
   <site-list version="6">
     <site url="https://mysilverlightsite.com/path/to/app.html" comment="For Silverlight">
       <compat-mode>Default</compat-mode>
       <open-in>IE11</open-in>
     </site>
   </site-list>
   ```
2. [Download and install the administrative
   template](https://learn.microsoft.com/deployedge/configure-microsoft-edge#1-download-and-install-the-microsoft-edge-administrative-template)
   (ADMX + ADML).
3. Run `gpedit.msc`.
4. Navigate to **Computer Configuration > Administrative Templates > Microsoft
   Edge**.
5. Enable **Configure Internet Explorer integration** and set it to **Internet
   Explorer mode**.
6. Enable **Configure the Enterprise Mode Site List** and enter the path to
   the Enterprise Site List created in Step 1.
7. Run `gpupdate /force` to refresh Group Policies
8. Restart Microsoft Edge (e.g. using `edge://restart`).
9. Confirm that both settings appear in `edge://policy`.


#### Registry

For Windows versions which do not support `gpedit.msc`, the policies can be set
directly in the Windows Registry.  For example, using PowerShell:

```ps
$key = "HKLM:\SOFTWARE\Policies\Microsoft\Edge"
New-Item -Path $key -Force | Out-Null
New-ItemProperty -Path $key -Name "InternetExplorerIntegrationLevel" -PropertyType DWord -Value 1 -Force
New-ItemProperty -Path $key -Name "InternetExplorerIntegrationSiteList" -PropertyType String -Value "$PathToSiteListFromStep1" -Force
```


## Troubleshooting

If Silverlight still doesn't work, confirm that the plugin is enabled:

1. Open **Internet Options** in **Control Panel** (or run `inetcpl.cpl`).
2. Switch to the **Programs** tab, then Click **Manage add-ons**.
3. Confirm Microsoft Silverlight appears in the plugin list and is Enabled.

It may also be necessary to [disable Enhanced Security Mode in Microsoft
Edge](https://www.elevenforum.com/t/enable-or-disable-enhanced-security-mode-in-microsoft-edge.12727/).
