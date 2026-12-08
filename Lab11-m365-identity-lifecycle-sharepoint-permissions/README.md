# Lab 11: Microsoft 365 Identity Lifecycle (Starter–Changer–Leaver) & SharePoint Permissions

## 1. Overview & Objectives

This lab shows how to manage the full identity lifecycle (**Starter–Changer–Leaver**) across **Microsoft Entra ID**, **Microsoft 365 Admin Center**, **Microsoft Teams**, and **SharePoint Online**. Instead of assigning permissions directly to individual users, access is controlled through Entra ID groups to apply the **Principle of Least Privilege (PoLP)** and keep offboarding simple and auditable.

**Key objectives:**
* Create and separate a **Microsoft 365 Group** (for team collaboration) and an **Assigned Security Group** (for restricted SharePoint access) using clear naming conventions.
* Provision a new test user (**Starter** phase) with a **Microsoft 365 Business Standard** license and verify cross-portal group membership synchronization in Entra ID.
* Grant granular `Read` permissions in **SharePoint Online** (**Changer** phase) through an Entra ID Security Group rather than individual user accounts.
* Execute a secure offboarding process (**Leaver** phase) by blocking sign-in, revoking active sessions, setting up email forwarding, removing group memberships, and reclaiming the license.
* Verify final account compliance and extract directory audit logs using **Microsoft Graph PowerShell**.

---

## 2. Lab Environment & Architecture

| Platform / Tool | Resource / Scope | Purpose |
| :--- | :--- | :--- |
| **Microsoft Entra ID** | Cloud Tenant (`<tenant>.onmicrosoft.com`) | Central directory for user identities, Security Groups, session revocation, and audit logs. |
| **Microsoft 365 Admin Center** | `admin.microsoft.com` | User provisioning, license assignment, mailbox forwarding, and sign-in blocking. |
| **Microsoft Teams & SharePoint Online** | `Finance Team` workspace & site | Collaboration workspace and document site with custom permission levels. |
| **Test Identity** | `Elena Gomez` (`elena.gomez@<tenant>.onmicrosoft.com`) | Standard user account (*Finance Officer*, *Finance* department) used to test the full JML lifecycle. |
| **PowerShell 7 + Microsoft Graph SDK** | Local administrative workstation | Automated post-offboarding compliance checks and Entra ID audit log queries. |

### Repository Structure

```text
Lab11-m365-identity-lifecycle-sharepoint-permissions/
├── README.md
└── Screenshots/
    └── Def/
        └── Def_Redacted/
            ├── Captura de pantalla 2026-12-06 112755.png
            ├── Captura de pantalla 2026-12-06 112841.png
            ├── Captura de pantalla 2026-12-06 155513.png
            ├── Captura de pantalla 2026-12-06 160046.png
            ├── Captura de pantalla 2026-12-06 160401.png
            ├── Captura de pantalla 2026-12-06 163000.png
            ├── Captura de pantalla 2026-12-06 164020.png
            ├── Captura de pantalla 2026-12-06 164627.png
            ├── Captura de pantalla 2026-12-06 164950.png
            ├── Captura de pantalla 2026-12-06 165525.png
            ├── Captura de pantalla 2026-12-06 165628.png
            └── Captura de pantalla 2026-12-06 170240.png
```

---

## 3. Security Controls Summary

| Control / Group Name | Target / Scope | Configured Settings | Security & Operational Purpose |
| :--- | :--- | :--- | :--- |
| `Finance Team` | Microsoft 365 Group (Private) | • Collaborative Teams workspace<br>• Associated SharePoint site | Separates general department collaboration from restricted document permissions. |
| `SG-SharePoint-Finance-Restricted` | Entra ID Security Group (Assigned) | • SharePoint permission level: `Read`<br>• Direct member: `Elena Gomez` | Enforces group-based least-privilege access so permissions can be granted or revoked cleanly. |
| **Leaver Containment** | `Elena Gomez` account | • Sign-in blocked (`AccountEnabled: False`)<br>• Refresh tokens revoked (`Revoke sessions`) | Stops new logins immediately and invalidates active browser or app tokens. |
| **Continuity & License Hygiene** | `Elena Gomez` mailbox & license | • Email forwarding enabled (copy kept)<br>• All groups and M365 license removed | Preserves incoming business emails while removing residual access and freeing paid licenses. |

---

## 4. Step-by-Step Implementation & Verification

### Phase 1: Group Architecture & Naming Conventions

1. Opened **Microsoft 365 Admin Center > Teams & groups > Active teams & groups** and created a private **Microsoft 365 Group** named `Finance Team` with a connected Microsoft Teams workspace.

![Finance Team Group Created](Screenshots/Def/Def_Redacted/Captura%20de%20pantalla%202026-12-06%20112755.png)

2. Opened **Microsoft Entra Admin Center > Identity > Groups > All groups** and created an **Assigned Security Group** named `SG-SharePoint-Finance-Restricted` to manage restricted SharePoint permissions.

![Security Group Creation](Screenshots/Def/Def_Redacted/Captura%20de%20pantalla%202026-12-06%20112841.png)

3. Filtered the Entra ID groups list to verify that both `Finance Team` (*Microsoft 365*) and `SG-SharePoint-Finance-Restricted` (*Security*) were active in the directory.

![Entra ID Groups Verification](Screenshots/Def/Def_Redacted/Captura%20de%20pantalla%202026-12-06%20155513.png)

---

### Phase 2: Starter — User Onboarding & Provisioning

1. Opened **Microsoft 365 Admin Center > Users > Active users > Add a user** and created the test account `Elena Gomez` (`elena.gomez@<tenant>.onmicrosoft.com`) with location set to **Spain**, job title **Finance Officer**, department **Finance**, and a **Microsoft 365 Business Standard** license.

![User Provisioning Summary](Screenshots/Def/Def_Redacted/Captura%20de%20pantalla%202026-12-06%20160046.png)

2. Assigned `Elena Gomez` to `Finance Team` and verified in **Microsoft Entra Admin Center > Users > Elena Gomez > Groups** that the membership synchronized to the directory.

![Starter Group Membership](Screenshots/Def/Def_Redacted/Captura%20de%20pantalla%202026-12-06%20160401.png)

---

### Phase 3: Changer — Granular SharePoint Permissions via Security Group

1. Opened the `Finance Team` SharePoint site, navigated to **Settings > Site permissions > Advanced permissions settings**, and selected **Grant Permissions**.
2. Added `SG-SharePoint-Finance-Restricted` with the **Read** permission level (with email invitations disabled) and confirmed it appeared in the site permissions list as a *Domain Group*.

![SharePoint Advanced Permissions](Screenshots/Def/Def_Redacted/Captura%20de%20pantalla%202026-12-06%20163000.png)

3. Opened `SG-SharePoint-Finance-Restricted` in **Microsoft Entra Admin Center > Groups > Members** and added `Elena Gomez` as a direct member so the permission change was recorded in Entra ID audit logs.

![Security Group Member Added](Screenshots/Def/Def_Redacted/Captura%20de%20pantalla%202026-12-06%20164020.png)

> **Architectural Note (Cumulative Permissions):** In SharePoint Online, permissions are additive. Because `Elena Gomez` is already a member of `Finance Team` (which grants `Edit` rights via `Finance Team Members`), assigning `Read` via `SG-SharePoint-Finance-Restricted` at the root site level validates Entra ID group-to-SharePoint mapping without reducing her effective `Edit` permission. In production, restricted access is enforced by breaking permission inheritance (*Stop Inheriting Permissions*) on a specific document library or assigning the Security Group to a separate confidential site.

---

### Phase 4: Leaver — Secure Offboarding & Mail Continuity

1. **Block Sign-In & Revoke Active Sessions:**
   * In **Microsoft 365 Admin Center > Active users > Elena Gomez > Account**, selected **Block sign-in** and saved the change.
   * In **Microsoft Entra Admin Center > Users > Elena Gomez > Overview**, clicked **Revoke sessions** to invalidate all refresh tokens immediately.

![Entra ID Revoke Sessions](Screenshots/Def/Def_Redacted/Captura%20de%20pantalla%202026-12-06%20164627.png)

2. **Configure Mail Forwarding (Before License Removal):**
   * Under **Mail > Email forwarding > Manage email forwarding**, enabled forwarding to the administrator mailbox and checked **Keep a copy of forwarded email in this mailbox**.
   * *Production Note:* In a real production environment, the user mailbox is converted to a **Shared Mailbox** before removing the paid license so historical emails and forwarding remain active without consuming a license.

![Manage Email Forwarding](Screenshots/Def/Def_Redacted/Captura%20de%20pantalla%202026-12-06%20164950.png)

3. **Remove Group Memberships & Reclaim License:**
   * Removed `Elena Gomez` from `Finance Team` and `SG-SharePoint-Finance-Restricted`.
   * Opened the **Licenses and apps** tab, unchecked **Microsoft 365 Business Standard**, and saved changes to confirm `Licenses (0)` and `Apps (0)`.

![License Reclaimed](Screenshots/Def/Def_Redacted/Captura%20de%20pantalla%202026-12-06%20165525.png)

4. Refreshed the **Account** tab to confirm that the account showed **Sign-in blocked** and no listed memberships under **Groups** (verified as `ActiveGroups : 0` via Microsoft Graph in Phase 5).

![Final Account State](Screenshots/Def/Def_Redacted/Captura%20de%20pantalla%202026-12-06%20165628.png)

---

### Phase 5: Compliance Verification & Audit Logging (Microsoft Graph)

1. Connected to **Microsoft Graph** in PowerShell 7 using read-only scopes and ran a compliance check to verify that sign-in was disabled (`False`), active licenses and groups were `0`, and refresh tokens had a valid revocation timestamp:

```powershell
Connect-MgGraph -Scopes "User.Read.All", "Group.Read.All", "AuditLog.Read.All"

$upn = "elena.gomez@<tenant>.onmicrosoft.com"
$user = Get-MgUser -UserId $upn -Property Id, DisplayName, AccountEnabled, AssignedLicenses, SignInSessionsValidFromDateTime
$groups = Get-MgUserMemberOf -UserId $user.Id

[PSCustomObject]@{
    DisplayName     = $user.DisplayName
    AccountEnabled  = $user.AccountEnabled
    ActiveLicenses  = @($user.AssignedLicenses).Count
    ActiveGroups    = @($groups).Count
    TokensRevokedAt = $user.SignInSessionsValidFromDateTime
} | Format-List
```

2. Queried the Entra ID `directoryAudits` endpoint via `Invoke-MgGraphRequest` to confirm that group removals, token revocation (`Update StsRefreshTokenValidFrom Timestamp`), license changes, and user updates were logged with `success`:

```powershell
$filter = "targetResources/any(t: t/userPrincipalName eq '$upn')"
$uri = "[https://graph.microsoft.com/v1.0/auditLogs/directoryAudits](https://graph.microsoft.com/v1.0/auditLogs/directoryAudits)?`$filter=$filter&`$top=15"
(Invoke-MgGraphRequest -Method GET -Uri $uri).value |
    Select-Object activityDateTime, category, activityDisplayName, result |
    Format-Table -AutoSize
```

![PowerShell Compliance and Audit Logs](Screenshots/Def/Def_Redacted/Captura%20de%20pantalla%202026-12-06%20170240.png)

---

## 5. Troubleshooting & Lessons Learned

### 5.1 Missing "Sign out of all sessions" Option in Microsoft 365 Admin Center
* **Problem:** When blocking sign-in for `Elena Gomez` in **Microsoft 365 Admin Center**, the **Sign out of all sessions** link was not visible under the **Account** tab.
* **Cause:** Microsoft 365 Admin Center hides that option if the user account has never completed an interactive sign-in.
* **Solution:** Used **Revoke sessions** directly from the user's **Overview** blade in **Microsoft Entra Admin Center**, which is always available and updates `SignInSessionsValidFromDateTime` immediately.

### 5.2 Microsoft Graph PowerShell v2 SDK Properties & Missing Reports Submodule
* **Problem:** Running `Get-MgUser` with `-Property` returned an empty `$user.Id` (causing `Get-MgUserMemberOf` to fail), `RefreshTokensValidFromDateTime` returned blank, and `Get-MgAuditLogDirectoryAudit` was not recognized because the `Microsoft.Graph.Reports` submodule was not installed.
* **Solution:** Explicitly included `Id` and `SignInSessionsValidFromDateTime` in the `-Property` list, and queried `https://graph.microsoft.com/v1.0/auditLogs/directoryAudits` directly with `Invoke-MgGraphRequest` without installing extra modules.