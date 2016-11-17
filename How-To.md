# How to Use this Stuff

After you have exported both the Weapons and Armor from DIM to a local folder on your machine, the first step is to open a PowerShell Command Line and then change to the directory you placed the export files in.

`cd C:\Temp\Upload`

[[https://github.com/me-g33k/DIM-excelVBA/blob/master/images/DeV01.png|alt=dir01]]

The next step is to fix an issue with the special character in the Häkke foundary name. This small snippet of PowerShell does that.

`(Get-Content destinyWeapons.csv).replace('Ã¤', 'ä') | Set-Content destinyWeapons.csv`

[[https://github.com/me-g33k/DIM-excelVBA/blob/master/images/DeV02.png|alt=dir02]]

It's not relevant for the Armor file.

_ignore the port.ps1 file. It's actually fixExport.ps1 (this is not the code you're looking for...)_

Next we dot source the _fixExport.ps1_ function that fixes the headers and sorts the file contents.

`. c:\Temp\Upload\fixExport.ps1`

This script changes the headers on both files to allow for additional "Node" column headers. This allows the creation of tables in Excel later on. The Script also sorts the contents of the Armor and Weapons files by Name. This script was written for PowerShell 2.0 and above. It also assumes the default export names of _destinyWeapons.csv_ and _destinyArmor.csv_ were used. To run the function after dot sourcing done above simply issue the following commands:

`fixExport destinyWeapons.csv`

`fixExport destinyArmor.csv`

[[https://github.com/me-g33k/DIM-excelVBA/blob/master/images/DeV03.png|alt=dir03]]

After this step, the files are ready for importing into Excel.

## Working with the VBA file

I have included the source file for the code in _excelFormatDIMData.bas_. This is for those who like to see what's behind the curtains. I recommend creating a blank excel file and then importing the VBA module into it.

For those who are trusting enough, I also included an .xlsm file (_fixDIMExports.xlsm_) that can be saved into the working location.

For this next step, simply open the .xlsm file allowing macros it houses to run.

Then double-click on one of the export files to open that in Excel. In the example below I am using the weapons file.

[[https://github.com/me-g33k/DIM-excelVBA/blob/master/images/DeV09.png|alt=ss09]]

Once the .csv file is open in excel, simply press ALT-F8 to call up the Macro dialog box. There should be two choices:

* fixWeapons
* fixArmor

[[https://github.com/me-g33k/DIM-excelVBA/blob/master/images/DeV10.png|alt=ss10]]

Run the appropriate one and all of the formatting should take place. 

[[https://github.com/me-g33k/DIM-excelVBA/blob/master/images/DeV11.png|alt=ss11]]

[[https://github.com/me-g33k/DIM-excelVBA/blob/master/images/DeV12.png|alt=ss12]]

The macro will also auto-save the file to C:\temp\. You can change that in the code if you wish.

[[https://github.com/me-g33k/DIM-excelVBA/blob/master/images/DeV07.png|alt=ss07]]

That's all there is to it!




