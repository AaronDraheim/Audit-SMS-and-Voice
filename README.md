# Entra Authentication Methods Audit

An interactive, read-only PowerShell script that audits how users are registered for authentication in Microsoft Entra ID. It uses the Microsoft Graph PowerShell SDK and exports one row per user.

The audit focuses on SMS and voice retirement readiness. It shows which users depend on phone-based methods. It also shows which users already have at least two stronger methods registered (the `Migration Ready` column).

## Contents

- [How it works](#how-it-works)
- [How `Migration Ready` is calculated](#how-migration-ready-is-calculated)
- [Prerequisites](#prerequisites)
- [Permissions](#permissions)
- [Usage](#usage)
- [Output](#output)
- [Data sources](#data-sources)
- [Known limitations](#known-limitations)
- [Disclaimer](#disclaimer)
- [Microsoft Documentation](#microsoft-documentation)

## How it works

1. **Connect.** From the main menu, choose option 1. The script disconnects any existing Graph session and then signs in interactively with four delegated scopes (see [Permissions](#permissions)).
2. **Choose scope.** Select **Enabled accounts** or **All accounts**, then one of three audit modes:

   | Mode | What it does | Prompts |
   |---|---|---|
   | Sample | Audits the first *N* users returned by Graph (after filters). It is not a random sample. | Sample size, optional domain filter |
   | Full tenant | Audits every user that matches the filters. | Optional domain filter |
   | Specific UPN(s) | Audits only the UPNs you enter. | Comma-separated UPNs |

   The domain filter applies to Sample and Full modes only. The Enabled scope removes users where `AccountEnabled` is not `true`.
3. **Read the tenant SMS policy once.** The script reads the SMS authentication method configuration and reports its state in the console and in every row (`TenantSmsPolicyState`).
4. **Retrieve users and the registration report.**
   - Full and Sample modes read the whole authentication methods registration report once.
   - Specific UPN mode reads the registration record for each targeted user only.
5. **Query each user.** For every user the script collects:
   - per-user MFA state
   - phone methods (type, number, and access mode)
   - the full authentication method inventory
   - security question status
   - SMS capability (from live phone data and the registration report)
   - sign-in preferences (system-preferred or user-preferred, and default method)
6. **Export.** Results are sorted by UPN and written to the output folder (see [Output](#output)).

The script never changes the tenant. It only reads data.

## How `Migration Ready` is calculated

`Migration Ready` is `True` when the user has **two or more distinct registered methods other than SMS and voice**.

**Methods that count**

| Method |
|---|
| Microsoft Authenticator |
| Authenticator (passwordless) |
| FIDO2 security key |
| Hardware OATH token |
| Software OATH |
| Windows Hello for Business |
| Passkey (platform credential) |

**Methods that are detected and listed but do not count**

| Method | Why |
|---|---|
| Phone: mobile, alternate mobile, office, or unknown type | SMS and voice are the methods being retired. |
| Email | Not an MFA method. |
| Temporary Access Pass | Temporary, not a durable registered method. |
| Security questions | Being phased out. They are tracked separately in `SecurityQuestionsRegistered`. |

Excluded methods still appear in `AllRegisteredAuthMethods`. `CountableRegisteredAuthMethods` and `CountableRegisteredAuthMethodCount` show exactly what was counted.

Two things to keep in mind when you review results:

- Windows Hello for Business and platform credentials count as methods. Decide whether device-bound credentials meet your readiness bar.
- If the authentication method query fails for a user, that user shows no countable methods and `Migration Ready` is `False`. Review `AllRegisteredAuthMethods` for unexpected blanks.

### How SMS capability is determined

- `MobilePhoneRegistered` is `True` when the user has a mobile-type phone method, or the registration report lists `mobilePhone` or `sms`.
- `SmsMfaLikelyAvailable` equals `MobilePhoneRegistered`. It is an indicator based on registration data only. It does not evaluate whether policy or user targeting actually permits SMS.
- `PhoneAccessMode` is:
  - `SMS and voice call (mobile)` if a mobile number is registered
  - `Voice call only` if only alternate mobile or office numbers are registered
  - `None` otherwise

## Prerequisites

- Windows PowerShell 5.1 or PowerShell 7 (PowerShell 7 recommended)
- Microsoft Graph PowerShell SDK modules:
  - `Microsoft.Graph.Authentication`
  - `Microsoft.Graph.Users`
  - `Microsoft.Graph.Identity.SignIns`
  - `Microsoft.Graph.Reports`
- Optional: `ImportExcel` for `.xlsx` output. Without it, the script writes `.csv`.

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser
Install-Module ImportExcel -Scope CurrentUser # optional
```

## Permissions

The script requests these **delegated** scopes at sign-in:

| Scope | Used for |
|---|---|
| `User.Read.All` | Enumerating users |
| `UserAuthenticationMethod.Read.All` | Reading each user's registered methods |
| `AuditLog.Read.All` | Reading the authentication methods registration report |
| `Policy.Read.All` | Reading the tenant SMS method policy |

The signed-in account also needs a Microsoft Entra role that allows reading user authentication methods and authentication method reports. An administrator may need to grant consent to the scopes.

## Usage

Save the script as `AuthMethodsAudit.ps1` (or your preferred name), then run:

```powershell
.\AuthMethodsAudit.ps1
.\AuthMethodsAudit.ps1 -OutputFolder 'D:\Reports'
```

| Parameter | Default | Description |
|---|---|---|
| `-OutputFolder` | `C:\Temp` | Folder for exported files. It is created if it does not exist. |

Menu:

```
===== MAIN MENU =====
1. Disconnect / Reconnect Microsoft Graph
2. Audit Enabled Accounts
3. Audit All Accounts
Q. Quit
```

Typical flow: choose **1** to sign in, choose **2** or **3**, then choose **1** (sample), **2** (full), or **3** (specific UPNs). Start with a sample or specific UPNs to validate results before running a full tenant audit.

## Output

Each run writes two files:

| File | Written when |
|---|---|
| `.xlsx` (worksheet `AuditResults`, formatted table) | `ImportExcel` is installed |
| `.csv` (UTF-8) | `ImportExcel` is not installed |
| `.txt` (list format) | Always |

File name pattern:

```
AuthAudit_<Scope>_<Mode>_<Filter>_<yyyyMMdd_HHmm>
```

- `<Scope>`: `Enabled` or `All`
- `<Mode>`: `Sample<N>`, `Full`, or `TargetedUPN`
- `<Filter>`: `SpecificUPNs`, the domain list, or `AllDomains`

### Columns

| Column | Description |
|---|---|
| `UserPrincipalName`, `Email`, `AccountEnabled`, `Domain` | User identity details |
| `PerUserMfaState` | Legacy per-user MFA state, or `Unavailable` |
| `SignInMode` | `SystemPreferred`, `UserPreferred`, or `Unknown` |
| `UserDefaultSignInMethod` | The user's preferred secondary method, or `Unavailable` |
| `SystemPreferredEnabled` | Whether system-preferred authentication is enabled for the user |
| `IsMfaRegistered`, `IsMfaCapable` | From the registration report |
| `TenantSmsPolicyState` | State of the tenant SMS method policy (`enabled`, `disabled`, `Unavailable`, or `Unknown`) |
| `MobilePhoneRegistered` | A mobile-type phone method is registered |
| `SmsMfaLikelyAvailable` | Indicator that SMS may be usable (registration data only) |
| `SecurityQuestionsRegistered` | Security questions are registered (informational) |
| `AllRegisteredAuthMethods` | Every detected method, including excluded ones |
| `CountableRegisteredAuthMethods` | Methods counted toward readiness |
| `CountableRegisteredAuthMethodCount` | Number of distinct countable methods |
| `Migration Ready` | `True` if the count is 2 or more |
| `PhoneTypes` | Registered phone method types |
| `PhoneAccessMode` | SMS and voice, voice only, or none |

## Data sources

| Data | Source |
|---|---|
| Users | `Get-MgUser` |
| Registered methods | `Get-MgUserAuthenticationMethod`, `Get-MgUserAuthenticationFido2Method`, `Get-MgUserAuthenticationPhoneMethod` |
| Hardware OATH fallback | Graph **beta** `/users/{id}/authentication/hardwareOathMethods` |
| Registration report | `Get-MgReportAuthenticationMethodUserRegistrationDetail` (full and sample), Graph **beta** `/reports/authenticationMethods/userRegistrationDetails/{id}` (specific UPNs) |
| Per-user MFA state | Graph **beta** `/users/{id}/authentication/requirements` |
| Sign-in preferences | Graph **beta** `/users/{id}/authentication/signInPreferences` |
| Tenant SMS policy | Graph **beta** `/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/Sms` |

## Known limitations

- **Beta endpoints.** Several calls use Microsoft Graph beta APIs. Beta APIs can change without notice and are not supported for production use.
- **Errors are swallowed.** If a lookup fails (permissions, throttling, missing data), the script records `Unavailable`, `Unknown`, or an empty value and continues. It does not stop or log the underlying error.
- **Per-user calls.** The script makes several Graph calls for each user. Large tenants take a long time and may be throttled. Use sample or UPN mode first. Microsoft recommends the authentication method registration and usage reporting APIs for tenant-wide auditing instead of iterating the per-user methods APIs.
- **Sample is not random.** Sample mode takes the first *N* users returned.
- **Domain filter scope.** The domain filter is not applied in specific UPN mode.
- **SMS indicator only.** `SmsMfaLikelyAvailable` does not confirm that SMS sign-in or MFA is permitted by policy for the user.
- **Interactive only.** The script uses delegated sign-in and a menu. It is not designed for unattended runs.
- **Report data may lag.** The registration report is a reporting source and may not reflect changes made moments ago.

## Disclaimer

The sample scripts are not supported under any Microsoft standard support program or service. The sample scripts are provided AS IS without warranty of any kind. Microsoft further disclaims all implied warranties including, without limitation, any implied warranties of merchantability or of fitness for a particular purpose. The entire risk arising out of the use or performance of the sample scripts and documentation remains with you. In no event shall Microsoft, its authors, or anyone else involved in the creation, production, or delivery of the scripts be liable for any damages whatsoever (including, without limitation, damages for loss of business profits, business interruption, loss of business information, or other pecuniary loss) arising out of the use of or inability to use the sample scripts or documentation, even if Microsoft has been advised of the possibility of such damages.

## Microsoft Documentation

- Microsoft Entra authentication overview: https://learn.microsoft.com/en-us/entra/identity/authentication/overview-authentication
- Authentication methods policy: https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-methods-manage
- Microsoft Entra authentication methods API overview (Microsoft Graph): https://learn.microsoft.com/en-us/graph/api/resources/authenticationmethods-overview?view=graph-rest-1.0
