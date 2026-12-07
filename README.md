# Windows 365 Cloud PC Customization

This repository contains code samples and administrator guidance for customizing
Windows 365 Cloud PCs:

1. Package customization scripts and a logo as an Intune Win32 app.
2. Configure Company Portal to be installed automatically during Cloud PC
   provisioning.

## 1. Windows 365 customization sample

The [PreinstallApp sample](IntuneApps/PreinstallApp) contains the scripts, logo,
and Intune app metadata for a customization app.

| File | Purpose |
| --- | --- |
| [install.ps1](IntuneApps/PreinstallApp/install.ps1) | Installs the current LTS .NET SDK and the latest 64-bit Git for Windows if their commands are not already available. |
| [detect.ps1](IntuneApps/PreinstallApp/detect.ps1) | Refreshes the process PATH from the machine and user PATH values, then checks for both `dotnet.exe` and `git.exe`. Returns exit code `0` with detection output when both are found, or `1` otherwise. |
| [uninstall.ps1](IntuneApps/PreinstallApp/uninstall.ps1) | Placeholder only: reports that uninstall is not implemented and exits with code `0`. It does not remove installed software. |
| [logo.png](IntuneApps/PreinstallApp/logo.png) | Logo for the Intune app. |
| [metadata.json](IntuneApps/PreinstallApp/metadata.json) | Intune app metadata describing the display name, install experience, assignment intent, and publisher. |


### Script encoding requirement

**All PowerShell scripts must be saved as UTF-8 with BOM**, including install,
uninstall, and detection scripts. 

In VS Code, open the script, select the encoding indicator in the status bar,
choose **Save with Encoding**, and select **UTF-8 with BOM**.

### Intune app metadata

The sample [metadata.json](IntuneApps/PreinstallApp/metadata.json) contains:

```json
{
  "displayName": "PreinstallApp",
  "installExperience": "system",
  "assignmentIntent": "available",
  "publisher": "Contoso"
}
```

| Property | Description |
| --- | --- |
| `displayName` | App name shown in Intune and Company Portal. |
| `installExperience` | `system` runs installation in the system context; `user` runs it in the user context. Select a context compatible with your scripts. |
| `assignmentIntent` | `available` makes the app available for users to install from Company Portal; `required` installs the app automatically for the assigned target. |
| `publisher` | Publisher shown in the app information. |

## 2. Install Company Portal by default on Cloud PCs

The customization sample does **not** install Company Portal. Administrators can
instead use automatic Windows Autopilot device preparation to install Company
Portal during Windows 365 Cloud PC provisioning.

Follow the detailed [Company Portal installation guide](Steps%20to%20install%20CompanyPortal%20via%20DPP.md).

## Contributing

If you are interested in fixing issues and contributing directly to the codebase, please see the document [How to Contribute](https://github.com/microsoft/vscode/wiki/How-to-Contribute), which covers the following:

* [How to build and run from source](https://github.com/microsoft/vscode/wiki/How-to-Contribute)
* [The development workflow, including debugging and running tests](https://github.com/microsoft/vscode/wiki/How-to-Contribute#debugging)
* [Coding guidelines](https://github.com/microsoft/vscode/wiki/Coding-Guidelines)
* [Submitting pull requests](https://github.com/microsoft/vscode/wiki/How-to-Contribute#pull-requests)
* [Finding an issue to work on](https://github.com/microsoft/vscode/wiki/How-to-Contribute#where-to-contribute)
* [Contributing to translations](https://aka.ms/vscodeloc)

## Code of Conduct

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more information, see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

## Security
Microsoft takes the security of our software products and services seriously, which includes all source code repositories in our GitHub organizations.

Please do not report security vulnerabilities through public GitHub issues.

For security reporting information, locations, contact information, and policies, please review the latest guidance for Microsoft repositories at (https://docs.opensource.microsoft.com/releasing/securing-content/reporting-security-issues).

## License

Copyright (c) Microsoft Corporation. All rights reserved.

Licensed under the [MIT](LICENSE.txt) license.
