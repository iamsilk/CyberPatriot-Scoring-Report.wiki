# Scoring Report
The Scoring Report is a Windows Service which scores the user's progress based on comparing the configuration within the Configuration.dat file in the installation directory with the system's settings.

The output of the scoring report, by default, is saved in the 'Scoring Report.html' file. The format in which the report is outputted is manually configurable. This is explained in the [Formatting Outputs Wiki Page](./Formatting-Outputs).

The Scoring Report Windows Service starts automatically as the Local System user. This is because the user in which it runs as needs administrator privileges in order to get information about scored users and settings.

You can not run the Scoring Report as a regular user unless you are using some debugger. You may install/uninstall it as a service by passing the /i or /u argument respectively. Then you will need to start the service using some service manager.

Return codes when running as a user are as follows:
- -1 - Unknown
- 0 - Success
- 1 - No arguments specified
- 2 - Unknown argument
- 0x80004005 - Service already installed or uninstalled