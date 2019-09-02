Using the Translation Editor, you may change the format in which section details are output.

To do this, start the Translation Editor. The grid shown contains every header and the matching format.

The output is formatted with the .NET function [string.format](https://docs.microsoft.com/en-us/dotnet/api/system.string.format).

A summary of how this function works is as follows:
- {0} is replaced with the first parameter passed (zero-based)
- {1} is replaced with the second parameter passed
- ...

## Translation Documentation:
The following are the parameters for each translation, in the correct order:

### Shared
- True - 'True' or a correct translation
- False - 'False' or a correct translation
- Enabled - 'Enabled' or a correct translation
- Disabled - 'Disabled' or a correct translation
- Delimiter - Delimiter when displaying lists
### Users
- SectionUsers - Header of the Users section
- SecurityID - 'SID' or a correct translation
- Username - 'Username' or a correct translation
- UserExists - User's existence
  - Identifier used to identify the user (Security ID **OR** Username, **depending on config**)
  - Type of identifier used to identifier user (Translation 'SecurityID' or 'Username')
  - Status of existing (Translation 'True' or 'False')
  - User's username
  - User's security ID
- PasswordChanged - User's password status (changed for configured)
  - Identifier used to identify the user (Security ID **OR** Username, **depending on config**)
  - Type of identifier used to identifier user (Translation 'SecurityID' or 'Username')
  - User's username
  - User's security ID
- Password Expired - User's password expired status
  - Identifier used to identify the user (Security ID **OR** Username, **depending on config**)
  - Type of identifier used to identifier user (Translation 'SecurityID' or 'Username')
  - Status of password expired (Translation 'True' or 'False')
  - User's username
  - User's security ID
- PasswordChangeDisabled - User's password change disabled status
  - Identifier used to identify the user (Security ID **OR** Username, **depending on config**)
  - Type of identifier used to identifier user (Translation 'SecurityID' or 'Username')
  - Status of password change disabled (Translation 'True' or 'False')
  - User's username
  - User's security ID
- PasswordNeverExpires - User's password never expires status
  - Identifier used to identify the user (Security ID **OR** Username, **depending on config**)
  - Type of identifier used to identifier user (Translation 'SecurityID' or 'Username')
  - Status of password never expires (Translation 'True' or 'False')
  - User's username
  - User's security ID
- AccountDisabled - User's account status
  - Identifier used to identify the user (Security ID **OR** Username, **depending on config**)
  - Type of identifier used to identifier user (Translation 'SecurityID' or 'Username')
  - Status of user's account (Translation 'True' for enabled or 'False' for disabled)
  - User's username
  - User's security ID
- AccountLockedOut - User's account locked out status
  - Identifier used to identify the user (Security ID **OR** Username, **depending on config**)
  - Type of identifier used to identifier user (Translation 'SecurityID' or 'Username')
  - User's account locked out status (Translation 'True' or 'False')
  - User's username
  - User's security ID
### Groups
- SectionGroups - Header of the Groups section
- Group - Proper configuration of the group
  - Group's name
  - Member's usernames in the group, the delimiter is specified by 'Delimiter' translation
### Password Policy
- SectionPasswordPolicy - Header of the Password Policy section
- EnforcePasswordHistory - Password policy's setting for enforcing password history
  - Number of passwords to be remembered
- MaxPasswordAge - Password policy's setting for max password age
  - Number of days before the password must be reset
- MinPasswordAge - Password policy's setting for minimum password age
  - Number of days before a password can be reset
- MinPasswordLength - Password policy's setting for minimum password length
  - Minimum number of characters of the password
- PasswordComplexity - Password policy's setting for complexity requirements
  - Password must meet complexity requirements status (Translation 'Enabled' or 'Disabled')
- ReversibleEncryption - Password policy's setting for reversible encryption
  - Store passwords using reversible encryption status (Translation 'Enabled' or 'Disabled')
### Lockout Policy
- SectionLockoutPolicy - Header of the Account Lockout Policy section
- AccountLockoutDuration - Lockout policy's setting for lockout duration
  - Number of minutes of lockout duration
- AccountLockoutThreshold - Lockout policy's setting for invalid login attempts threshold
  - Number of invalid login attempts before lockout
- ResetLockoutCounterAfter - Lockout policy's setting for the time before invalid login attempts reset
  - Number of minutes before invalid login attempts reset
### Audit Policy
- SectionAuditPolicy - Header of the Audit Policy section
- AuditUnchanged - 'Unchanged' or a correct translation
- AuditSuccess - 'Success' or a correct translation
- AuditFailure - 'Failure' or a correct translation
- AuditBoth - 'Success, Failure' or a correct translation
- AuditPolicy - Audit policy setting
  - Name of audit policy setting
  - Setting of audit policy setting (Translation 'AuditUnchanged', 'AuditSuccess', 'AuditFailure', or 'AuditBoth')
### User Rights
- SectionUserRights - Header of the User Rights Assignment section
- UserRights - User rights definition
  - User rights definition title
  - User rights definition member's (names only) separated by Translation 'Delimiter'
### Security Options
- SectionSecurityOptions - Header of the Security Options section
- SecurityOptions - Security option
  - Title of security option
  - The setting of security option
### Installed Programs
- SectionInstalledPrograms - Header of the Installed Programs section
- Installed - 'Installed' or a correct translation
- Uninstalled - 'Uninstalled' or a correct translation
- InstalledPrograms - Installed program
  - Name of program
  - Installation status (Translation 'Installed' or 'Uninstalled')
### Prohibited Files
- SectionProhibitedFiles - Header of the Prohibited Files section
- ProhibitedFiles - Prohibited file deletion
  - Path to file
### Shares
- SectionShares - Header of the Shares section
- Shares - File share set properly
  - Title of share
  - Status of existing (Translation 'Exists' or 'Deleted')
### Startup
- SectionStartup - Header of the Startup section
- Startup - Startup object removed
  - Owner of the startup object
  - Name of the startup object
  - Command of the startup object
  - Type of startup (registry/startup folder)
  - Location of the startup object
### Firewall
- SectionFirewallProfiles - Header of the Firewall Profiles section
- SectionFirewallInboundRules - Header of the Firewall Inbound Rules section
- SectionFirewallOutboundRules - Header of the Firewall Outbound Rules section
- On - 'On' or a correct translation
- Off - 'Off' or a correct translation
- Allow - 'Allow' or a correct translation
- Block - 'Block' or a correct translation
- BlockAll - 'Block all connections' or a correct translation
- Yes - 'Yes' or a correct translation
- No - 'No' or a correct translation
- Domain - 'Domain' or a correct translation
- Private - 'Private' or a correct translation
- Public - 'Public' or a correct translation
- All - 'All' or a correct translation
- AllowConnection - 'Allow the connection' or a correct translation
- BlockConnection - 'Block the connection' or a correct translation
- FirewallProfileProperty - Firewall profile property
  - Profile Name (Domain/Public/Private, these are not changeable with translations)
  - Property name
  - Property value
- FirewallInboundRule - Removal of firewall inbound rule
  - Rule name
  - Rule group
  - Rule description
  - Rule profiles (Translation 'Domain', 'Private', 'Public', or 'All'. Separated by Translation 'Delimiter')
  - Rule status (Translation 'Enabled' or 'Disabled')
  - Rule action (Translation 'AllowConnection' or 'BlockConnection')
  - Application name
  - Service name
  - Local addresses
  - Remote addresses
  - Protocol
  - Local ports
  - Remote ports
- FirewallOutboundRule - Removal of firewall outbound rule
  - Rule name
  - Rule group
  - Rule description
  - Rule profiles (Translation 'Domain', 'Private', 'Public', or 'All'. Separated by Translation 'Delimiter')
  - Rule status (Translation 'Enabled' or 'Disabled')
  - Rule action (Translation 'AllowConnection' or 'BlockConnection')
  - Application name
  - Service name
  - Local addresses
  - Remote addresses
  - Protocol
  - Local ports
  - Remote ports
### Services
- SectionServices - Header of the Services section
- Service - Service properly configured
  - Service name
  - Service status
  - Service startup type
### Windows Features
- SectionFeatures - Header of the Windows Features section
- WindowsFeatureInstalled - Windows feature is installed
  - Name of windows feature
- WindowsFeatureUninstalled - Windows feature is Uninstalled
  - Name of windows feature
### Forensic Questions
- SectionForensics - Header of the Forensic Questions section
- AnswerCorrect - Forensic question properly answered
  - Title of forensic question
### Custom Registry
- SectionCustomRegistry - Header of Custom Registry section
- RegistryKeyCustomOutput - Main format of custom registry value checking
  - Custom output as set in configuration for this registry value
### Custom Processes
- SectionCustomProcessOutput - Header of Custom Processes section
- ProcessCustomOutput - Main format of custom process output checking
  - Custom output as set in configuration for this process
### Custom Files
- SectionCustomFiles - Header of Custom Files section
- CustomFilesCustomOutput - Main format of custom file checking
  - Custom output as set in configuration for this file
### Other
- SectionOther - Header of the Other section
- RemoteDesktop - Remote desktop allowance setting
  - The setting of remote desktop allowance
- HostFile - Host file contains only default entries