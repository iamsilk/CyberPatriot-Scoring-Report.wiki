# format.txt
This is the main formatted file, a.k.a. the basis of the entire output.

The formatting with this as the basis uses the .NET function [string.format](https://docs.microsoft.com/en-us/dotnet/api/system.string.format).

The parameters for this function are as follows in proper, incremental order:
- `{0}` - Integer value of total score for the competitor(s)
- `{1}` - Integer value of total score available on the system
- `{2:0.00}` - Percentage value of awarded score divided by total available. The addition of `:0.00` within the text forces two decimal places on the formatting. Details on formatting can be found within Microsoft's [documentation for the string.format function](https://docs.microsoft.com/en-us/dotnet/api/system.string.format)
- `{3}` - Date and time when the output file was generated based on score. Time is given in the system's time zone.
- `{4}` - String where all the sections are placed. The "meat" of the output. Takes into account the other formatting file specified earlier.