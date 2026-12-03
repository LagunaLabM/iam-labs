# Lab 10: Active Directory Security & Group Policy (GPO) Hardening

## 1. Overview & Objectives

This lab shows how to configure, apply, and verify baseline security settings in an on-premises Active Directory domain (`corp.example.test`) using Group Policy Objects (GPOs). Instead of applying all rules globally, policies are organized by Organizational Unit (OU) to restrict standard users, secure domain workstations, and enable security auditing.

**Key objectives:**
* Configure strong domain-wide password rules and account lockout thresholds using the **Default Domain Policy**.
* Secure pilot workstations (`Workstations-Pilot` OU) against unattended physical access, unauthorized USB drives, and unlogged authentication events using a computer GPO (`SEC-WS-Hardening`).
* Block access to administrative tools (`cmd.exe` and `regedit.exe`) for standard users (`Standard-Users` OU) using a user GPO (`SEC-USR-StandardRestrictions`).
* Verify policy application, registry settings, account lockout behavior, and Security Event Log records (`Event ID 4740`) using PowerShell and user sign-in tests.

---

## 2. Lab Environment & Architecture

| Role | Hostname | Operating System | Domain / OU Placement |
| :--- | :--- | :--- | :--- |
| **Domain Controller** | `LAB-DC01` | Windows Server 2025 | `corp.example.test` (`Domain Controllers`) |
| **Pilot Workstation** | `LAB-WS01` | Windows 11 Enterprise | `OU=Workstations-Pilot,DC=corp,DC=example,DC=test` |
| **Test Standard User** | `gpo.user` (`GPO User`) | Domain User Account | `OU=Standard-Users,DC=corp,DC=example,DC=test` |

### Repository Structure

```text
Lab10-AD-GPO-Security-Hardening/
├── README.md
└── Screenshots/
    └── Redacted/
        ├── 01-DC01-AD-OU-StandardUsers.png
        ├── 02-DC01-GPO-PasswordPolicy.png
        ├── 03-DC01-PS-PasswordPolicy-BeforeRefresh.png
        ├── 04-DC01-PS-DefaultPasswordPolicy.png
        ├── 05-DC01-GPO-WS-SecurityOptions.png
        ├── 06-DC01-GPO-WS-USB-Block.png
        ├── 07-DC01-GPO-WS-AdvancedAudit-AccountLogon.png
        ├── 08-DC01-GPO-WS-AdvancedAudit-LogonLogoff.png
        ├── 09-DC01-GPO-USR-Restrictions.png
        ├── 10-DC01-PS-GPO-Links.png
        ├── 11-WS01-PS-ComputerGPO.png
        ├── 12-WS01-PS-Audit-Registry.png
        ├── 13-WS01-USR-CMD-Blocked.png
        ├── 14-WS01-USR-Regedit-Blocked.png
        ├── 15-WS01-PS-UserGPO.png
        ├── 16-WS01-AccountLockout-Screen.png
        ├── 17-DC01-PS-Lockout-Event4740.png
        └── 18-DC01-PS-Unlock-PasswordReject.png
```

---

## 3. Security Controls Summary

| GPO Name | Linked Target | Scope | Configured Controls | Security Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Default Domain Policy** | `corp.example.test` | Computer | • Minimum password length: `14` chars<br>• Complexity: `Enabled`<br>• Maximum password age: `0` (no expiration)<br>• Lockout threshold: `5` invalid attempts<br>• Lockout duration & reset counter: `15` mins | Follows modern password length guidelines while protecting accounts against brute-force login attempts. |
| **SEC-WS-Hardening** | `OU=Workstations-Pilot` | Computer | • Machine inactivity limit: `300` seconds<br>• Force audit subcategory override: `Enabled`<br>• Removable Disks Deny Read/Write: `Enabled`<br>• Advanced Audit (`Success` & `Failure`): Credential Validation, Logon, Account Lockout | Protects unattended workstations, prevents data theft or malware via USB drives, and ensures detailed logon/lockout logging. |
| **SEC-USR-StandardRestrictions** | `OU=Standard-Users` | User | • Prevent access to `cmd.exe` (including `.bat`/`.cmd` scripts): `Enabled`<br>• Prevent access to `regedit.exe`: `Enabled` | Reduces the attack surface and prevents standard users from modifying system settings or running scripts. |

---

## 4. Step-by-Step Implementation & Verification

### Phase 1: Organizational Unit & Test User Setup (`LAB-DC01`)

1. Opened **Active Directory Users and Computers** (`dsa.msc`) on `LAB-DC01` and created a new Organizational Unit named **`Standard-Users`** at the domain root (`corp.example.test`) to separate non-administrative user policies.
2. Created a standard test user account **`GPO User`** (`gpo.user`) inside `OU=Standard-Users,DC=corp,DC=example,DC=test` and confirmed that `LAB-WS01` was located in `OU=Workstations-Pilot,DC=corp,DC=example,DC=test`.

![Standard-Users OU and GPO User in ADUC](Screenshots/Redacted/01-DC01-AD-OU-StandardUsers.png)

---

### Phase 2: Domain Password & Account Lockout Policy (`LAB-DC01`)

1. Opened **Group Policy Management** (`gpmc.msc`) and edited the **Default Domain Policy** under `Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies`:
   * **Password Policy:**
     * `Minimum password length`: **`14 characters`**
     * `Maximum password age`: **`0`** *(Password will not expire)*
     * `Password must meet complexity requirements`: **`Enabled`**
     * `Enforce password history`: **`24 passwords remembered`**
   * **Account Lockout Policy:**
     * `Account lockout threshold`: **`5 invalid logon attempts`**
     * `Account lockout duration`: **`15 minutes`**
     * `Reset account lockout counter after`: **`15 minutes`**

![Default Domain Policy - Password Policy](Screenshots/Redacted/02-DC01-GPO-PasswordPolicy.png)

2. Forced a policy update on `LAB-DC01` and checked the active domain password policy with PowerShell:

```powershell
gpupdate /force
Get-ADDefaultDomainPasswordPolicy | Select-Object MinPasswordLength, MaxPasswordAge, ComplexityEnabled, LockoutThreshold, LockoutDuration, LockoutObservationWindow
```

![PowerShell Verification of Default Domain Password Policy](Screenshots/Redacted/04-DC01-PS-DefaultPasswordPolicy.png)

---

### Phase 3: Workstation Hardening GPO (`SEC-WS-Hardening`)

1. Created and linked **`SEC-WS-Hardening`** to **`OU=Workstations-Pilot`**.
2. Configured **Security Options** (`Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options`):
   * `Interactive logon: Machine inactivity limit` → **`300 seconds`**
   * `Audit: Force audit policy subcategory settings (Windows Vista or later) to override audit policy category settings` → **`Enabled`**

![SEC-WS-Hardening Security Options](Screenshots/Redacted/05-DC01-GPO-WS-SecurityOptions.png)

3. Configured **Removable Storage Restrictions** (`Computer Configuration > Policies > Administrative Templates > System > Removable Storage Access`):
   * `Removable Disks: Deny read access` → **`Enabled`**
   * `Removable Disks: Deny write access` → **`Enabled`**

![SEC-WS-Hardening Removable Storage Restrictions](Screenshots/Redacted/06-DC01-GPO-WS-USB-Block.png)

4. Configured **Advanced Audit Policy Configuration** (`Computer Configuration > Policies > Windows Settings > Security Settings > Advanced Audit Policy Configuration > Audit Policies`):
   * **Account Logon:** `Audit Credential Validation` → **`Success and Failure`**
   * **Logon/Logoff:** `Audit Logon` → **`Success and Failure`** and `Audit Account Lockout` → **`Success and Failure`**

![Advanced Audit Policy - Account Logon](Screenshots/Redacted/07-DC01-GPO-WS-AdvancedAudit-AccountLogon.png)

![Advanced Audit Policy - Logon and Logoff](Screenshots/Redacted/08-DC01-GPO-WS-AdvancedAudit-LogonLogoff.png)

---

### Phase 4: Standard User Restrictions GPO (`SEC-USR-StandardRestrictions`)

1. Created and linked **`SEC-USR-StandardRestrictions`** to **`OU=Standard-Users`**.
2. Configured **System Restrictions** (`User Configuration > Policies > Administrative Templates > System`):
   * `Prevent access to the command prompt` → **`Enabled`** *(with `Disable the command prompt script processing also?` set to **`Yes`**)*
   * `Prevent access to registry editing tools` → **`Enabled`**

![SEC-USR-StandardRestrictions Settings](Screenshots/Redacted/09-DC01-GPO-USR-Restrictions.png)

3. Verified all GPO states and OU links on `LAB-DC01` using PowerShell:

```powershell
Get-GPO -All | Format-Table DisplayName, GpoStatus -AutoSize
Get-GPInheritance -Target "OU=Workstations-Pilot,DC=corp,DC=example,DC=test" | Select-Object -ExpandProperty GpoLinks | Format-Table DisplayName, Enabled, Order -AutoSize
Get-GPInheritance -Target "OU=Standard-Users,DC=corp,DC=example,DC=test" | Select-Object -ExpandProperty GpoLinks | Format-Table DisplayName, Enabled, Order -AutoSize
```

![PowerShell Audit of GPO Status and OU Links](Screenshots/Redacted/10-DC01-PS-GPO-Links.png)

---

### Phase 5: Client Enforcement & Verification (`LAB-WS01` & `LAB-DC01`)

#### 5.1 Computer Policy, Audit Settings & Registry Verification (`LAB-WS01`)

Ran `gpupdate /force` as `CORP\Administrator` on `LAB-WS01` and verified the applied computer GPOs, audit subcategories, and registry values:

```powershell
gpresult /r /scope:computer
auditpol /get /subcategory:"Credential Validation","Logon","Account Lockout"
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" -Name InactivityTimeoutSecs | Select-Object InactivityTimeoutSecs
Get-ChildItem "HKLM:\SOFTWARE\Policies\Microsoft\Windows\RemovableStorageDevices" | Get-ItemProperty | Select-Object Deny_Read, Deny_Write
```

![Computer RSOP on LAB-WS01](Screenshots/Redacted/11-WS01-PS-ComputerGPO.png)

![Auditpol and Registry Verification on LAB-WS01](Screenshots/Redacted/12-WS01-PS-Audit-Registry.png)

#### 5.2 Standard User Restrictions Testing (`CORP\gpo.user` on `LAB-WS01`)

Signed in to `LAB-WS01` as `CORP\gpo.user` and tried to open `cmd.exe` and `regedit.exe`, then verified the applied user GPO with `gpresult /r /scope:user`:

![Command Prompt Blocked for Standard User](Screenshots/Redacted/13-WS01-USR-CMD-Blocked.png)

![Registry Editor Blocked for Standard User](Screenshots/Redacted/14-WS01-USR-Regedit-Blocked.png)

![User RSOP on LAB-WS01](Screenshots/Redacted/15-WS01-PS-UserGPO.png)

#### 5.3 Account Lockout, Security Event 4740 & Minimum Password Length

1. Signed out of `LAB-WS01` and entered 5 wrong passwords in a row for `gpo.user`, which triggered the Windows account lockout message.

![Account Lockout Screen on LAB-WS01](Screenshots/Redacted/16-WS01-AccountLockout-Screen.png)

2. Checked the user status and Security Event Log on `LAB-DC01` to confirm `LockedOut : True`, `BadPwdCount : 5`, and **Event ID 4740** (*A user account was locked out*):

```powershell
Get-ADUser -Identity "gpo.user" -Properties LockedOut, AccountLockoutTime, BadPwdCount | Select-Object Name, LockedOut, AccountLockoutTime, BadPwdCount
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4740} -MaxEvents 1 | Format-List TimeCreated, Id, Message
```

![Account Lockout and Event ID 4740 on LAB-DC01](Screenshots/Redacted/17-DC01-PS-Lockout-Event4740.png)

3. Unlocked the account with PowerShell and tested setting a 10-character password (`Short2026!`), confirming that Active Directory blocks passwords shorter than 14 characters (`ADPasswordComplexityException`):

```powershell
Unlock-ADAccount -Identity "gpo.user"
Set-ADAccountPassword -Identity "gpo.user" -Reset -NewPassword (ConvertTo-SecureString "Short2026!" -AsPlainText -Force)
```

![Account Unlock and Short Password Reject](Screenshots/Redacted/18-DC01-PS-Unlock-PasswordReject.png)

---

## 5. Troubleshooting & Lessons Learned

### 5.1 Domain Controller GPO Refresh Delay (`Default Domain Policy`)

* **Problem:** Right after changing the password and lockout settings in the **Default Domain Policy** GUI on `LAB-DC01`, running `Get-ADDefaultDomainPasswordPolicy` still showed the old values (`MinPasswordLength : 7`, `LockoutThreshold : 0`).

![Initial Password Policy Output Before Refresh](Screenshots/Redacted/03-DC01-PS-PasswordPolicy-BeforeRefresh.png)

* **Cause:** Domain Controllers refresh Group Policy settings automatically every **5 minutes**, so changes are not immediately visible in Active Directory queries until a refresh runs.
* **Solution:** Ran `gpupdate /force` on `LAB-DC01` to apply the policy immediately and re-ran `Get-ADDefaultDomainPasswordPolicy`, confirming that `MinPasswordLength : 14` and `LockoutThreshold : 5` were active.

### 5.2 Windows 11 Sign-In Delay Before Account Lockout

* **Observation:** During the lockout test on `LAB-WS01`, Windows 11 showed *"Invalid credentials, delaying next attempt..."* after several failed logins before reaching the 5th attempt.
* **Lesson learned:** Modern Windows clients add a short built-in delay after repeated failed logins to slow down brute-force attempts; waiting a few seconds for the delay to finish before entering the 5th wrong password triggers the domain lockout and logs **Event ID 4740**.