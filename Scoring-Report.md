# Scoring Report
The Scoring Report is a Windows Service which scores the users progress based on comparing the configuration within the Configuration.dat file in the installation directory with the systems settings.

The output of the scoring report, by default, is saved in the 'Scoring Report.html' file. The format in which the report is outputted is manually configurable. This is explained partially later on.

The Scoring Report Windows Service starts automatically as the Local System user. This is because the user in which it runs as needs administrator privileges in order to get information about scored users and settings.

You can not run the Scoring Report as a regular user unless you are using some debugger. You may install/uninstall it as a service by passing the /i or /u argument respectively. Then you will need to start the service using some service manager.

Return codes when running as a user are as follows:
- -1 - Unknown
- 0 - Success
- 1 - No arguments specified
- 2 - Unknown argument
- 0x80004005 - Service already installed or uninstalled

The output of the scoring report is manually configurable and it is planned in the future to make this process simpler. Currently, you can specify different output files within the Configuration Tool in the Advanced tab; however, this is only the first step.

I will try to explain the formatting and process to creating your own customized output file; however, if you run into any issues, you may either ask or examine the [source code](https://github.com/Stephen3495/CyberPatriot-Scoring-Report/tree/master/Scoring%20Report/Scoring/Output) yourself to see the workings of the output management.

You must create a folder within the same directory as the specified output file. The name of this folder must be the name and extension of the output file, but with `_format` appended to the end.

For example, by default, the output file is `C:\CyberPatriot Scoring Report\Scoring Report.html`. The folder containing the formatting details has a total directory path of `C:\CyberPatriot Scoring Report\Scoring Report.html_format`.

Contained within this folder, currently, are the following files:
- format.txt - This is the main formatted file. Explained more later.
- section_nothing.txt - Text placed when nothing has been solved yet
- sectionhead_prefix.txt - Text preceding the header of a section
- sectionhead_suffix.txt - Text concluding the header of a section
- sectiontext_newline.txt - Text placed between each scored item of a section
- sectiontext_prefix.txt - Text preceding a scored item
- sectiontext_suffix.txt - Text concluding a scored item