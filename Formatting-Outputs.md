The output of the scoring report is manually configurable and it is planned in the future to make this process simpler. Currently, you can specify different output files within the Configuration Tool in the Advanced tab; however, this is only the first step.

I will try to explain the formatting and process to creating your own customized output file; however, if you run into any issues, you may either ask or examine the [source code](../tree/master/Scoring%20Report/Scoring/Output) yourself to see the workings of the output management.

You must create a folder within the same directory as the specified output file. The name of this folder must be the name and extension of the output file, but with `_format` appended to the end.

For example, by default, the output file is `C:\CyberPatriot Scoring Report\Scoring Report.html`. The folder containing the formatting details has a total directory path of `C:\CyberPatriot Scoring Report\Scoring Report.html_format`.

Contained within this folder, currently, are the following files:
- format.txt - This is the main formatted file. Explained later.
- section_nothing.txt - Text placed when nothing has been solved yet
- sectionhead_prefix.txt - Text preceding the header of a section
- sectionhead_suffix.txt - Text concluding the header of a section
- sectiontext_newline.txt - Text placed between each scored item of a section
- sectiontext_prefix.txt - Text preceding a scored item
- sectiontext_suffix.txt - Text concluding a scored item

## format.txt
This is the main formatted file, a.k.a. the basis of the entire output.

The formatting with this as the basis uses the .NET function [string.format](https://docs.microsoft.com/en-us/dotnet/api/system.string.format).

The parameters for this function are as follows in proper, incremental order:
- `{0}` - Integer value of total score for the competitor(s)
- `{1}` - Integer value of total score available on the system
- `{2:0.00}` - Percentage value of the awarded score divided by total available. The addition of `:0.00` within the text forces two decimal places on the formatting. Details on formatting can be found within Microsoft's [documentation for the string.format function](https://docs.microsoft.com/en-us/dotnet/api/system.string.format)
- `{3}` - Date and time when the output file was generated based on score. Time is given in the system's time zone.
- `{4}` - String where all the sections are placed. The "meat" of the output. Takes into account the other formatting file specified earlier.