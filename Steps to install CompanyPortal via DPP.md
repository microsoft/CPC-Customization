Official documents:
- [Step by step tutorial for Windows Autopilot device preparation in automatic mode for Windows 365 in Intune](https://learn.microsoft.com/en-us/autopilot/device-preparation/tutorial/automatic/automatic-workflow)

- [Use automated Autopilot device preparation with Windows 365](https://learn.microsoft.com/en-us/windows-365/enterprise/autopilot-device-preparation)

### 1. Create the device group
- In Entra ID, create a **static (Assigned)** security group, for example `W365-DPP-Devices`.
- Make sure the Intune Provisioning Client service principal exists
  - **Check:** in Entra **Enterprise applications**, clear the "Application type == Enterprise Applications" filter and search for the App ID f1346770-5b25-470b-88bd-d5744ab7952c. Either display name is fine as long as the App ID matches: Intune Provisioning Client or Intune Autopilot ConfidentialClient.
  - **Add it if missing:** run these Microsoft Graph PowerShell commands as an admin who can add service principals:
    ```powershell
    Install-Module Microsoft.Graph.Authentication
    Install-Module Microsoft.Graph.Applications
    Connect-MgGraph -Scopes "Application.ReadWrite.All"
    New-MgServicePrincipal -AppId f1346770-5b25-470b-88bd-d5744ab7952c
    ```
  - **Consent:** if the **Permissions requested** window appears, select **Consent on behalf of your organization**, then **Accept**.
- Add the **Intune Provisioning Client** service principal as an **owner** (App ID `f1346770-5b25-470b-88bd-d5744ab7952c`). Without that ownership assignment, the automatic add-to-group behavior at enrollment time won't work correctly. In some tenants, this service principal is called Intune Autopilot ConfidentialClient.

### 2. Add Company Portal in Intune
1. Select **Apps** > **All Apps** > **Create**.
2. In the **Select app type** pane, select **Microsoft Store app (new)** under the **Store app** section.
3. Search for **Company Portal** and select it.
4. Change **Install behavior** to **System**.
5. **Assignments:** set **Required** to the device group from step 1.

### 3. Create the device preparation policy (Automatic mode)
1. Browse to *Devices*, *Windows*, *Enrollment,* and select **Device preparation policies**. Here, click on **Create** and select **Automatic**.
2. **Device group** tab: select the group from step 1.
3. **Configuration settings** tab, under **Apps**: add **Company Portal**.

### 4. Attach it to the Cloud PC provisioning policy
1. In the Microsoft Intune admin center, go to **Devices → Windows 365 → Provisioning policies**. Create a new or edit an existing provisioning policy.
2. On the **Configuration** tab, select your Autopilot Device Preparation policy from the dropdown.
3. Set **Minutes allowed before device preparation fails**. Make it long enough for the Store download.
4. The policy must use the **Microsoft Entra join** join type. Only **Microsoft Entra join** is supported — hybrid Entra join is not supported for Device Preparation.
5. The policy only applies to Cloud PCs provisioned after you save it. To apply it to existing Cloud PCs, reprovision them.

### 5. Verify
- Check **Devices → Monitor → Windows Autopilot device preparation deployments**. Each Cloud PC should show Company Portal as Installed.
- On the Cloud PC, Company Portal should already be in the Start menu at first sign-in.