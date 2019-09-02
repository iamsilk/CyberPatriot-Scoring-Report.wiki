The Configuration Tool is used to configure the aspects of the system which are scored.

Starting up the Configuration Tool will show you all the sections which can be configured. The current format tries to replicate what you may see within secpol.msc or gpedit.msc within Windows (at least for Account/Local Policies).

The sections which are currently a part of this Scoring Report include:
- Account Policies
  - Password Policy
  - Account Lockout Policy
- Local Policies
  - Audit Policy
  - User Rights Assignment
  - Security Options
- Local Users
- Local Groups
- Installed Programs
- Prohibited Files
- Shares
- Startup
- Firewall
  - Profile details
  - Inbound/Outbound Rule Checking
- Services
- Windows Features
- Custom Registry checking
- Custom Process output checking
- Custom File checking
- Other
  - Remote Desktop Protocol
  - Host file entry checking

For specifying users, you may specify either a username or security ID. This is a feature because accounts such as the default administrator and guest may be renamed, but you may still need to address details regarding their accounts.

When specifying a security id, if the security id has a domain portion, replace it with the **domain** keyword. When checking security ids, **domain** is considered a wildcard.

All configurations can be saved by clicking the menu item File -> Save or Save As. Saving by default will save to the Configuration.dat file in the installation location.

Multiple output files can be specified within the Advanced tab. More details are provided within the **Scoring Report** section.

To prepare the system for practising, you can remove the Configuration Tool by clicking the menu item `File -> Remove Configuration Tool`. This will remove the Configuration Tool.exe and shortcut for all on the system. Nothing else is affected by this removal. 

The configuration file can still be copied to a system with the Configuration Tool or a copy of the Configuration Tool executable can be placed on the machine to read/modify the configuration again. Currently, the only countermeasure for this is changing the password and iv in ConfigurationManager.cs for both the Scoring Report and Configuration Tool, then recompiling. This will encrypt the config file with the specified password and initialization vector.