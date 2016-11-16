# How to Use this Stuff

After you have exported both the Weapons and Armor from DIM to a local folder on your machine, the first step is to open a PowerShell Command Line and then change to the directory you placed the export files in.

`cd C:\Temp\Upload`

The next step is to fix an issue with the special character in the Häkke foundary name. This small snippet of PowerShell does that.

`(Get-Content destinyWeapons.csv).replace('Ã¤', 'ä') | Set-Content destinyWeapons.csv`

It's not relevant for the Armor file.

Next we dot source the _fixExport.ps1_ function that fixes the headers and sorts the file contents.

`. c:\Temp\Upload\fixExport.ps1`

This script changes the headers on both files to allow for additional "Node" column headers. This allows the creation of tables in Excel later on. The Script also sorts the contents of the Armor and Weapons files by Name. This script was written for PowerShell 2.0 and above. It also assumes the default export names of destinyWeapons.csv and destinyArmor.csv were used. To run the function after dot sourcing done above simply issue the following commands:

`fixExport destinyWeapons.csv`
`fixExport destinyArmor.csv`

After this step, the files are ready for importing into Excel.

## Working with the VBA file

I have included the source file for the code in _excelFormatDIMData.bas_. This is for those who like to see what's behind the curtains. I recommend creating a blank excel file and then importing the VBA module into it.

For those who are trusting enough, I also included an .xlsm file (_fixDIMExports.xlsm_) that can be saved into the working location.

For this next step, simply open the .xlsm file allowing macros to run.

Then double-click on one of the export files to open that in Excel.

Once the .csv file is open in excel, simply press ALT-F8 to call up the Macro dialog box. There should be two choices:

* fixWeapons
* fixArmor

Run the appropriate one and all of the formatting should take place. The macro will also auto-save the file to C:\temp\. You can change that in the code if you wish.

That's all there is to it!




