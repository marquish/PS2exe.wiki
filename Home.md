PS2exe Creates an application (exe) file that can create self extracting archives from the source destination.
# Purpose
DevOPs role, automate the patch generation from several projects 

# Usage 
* Build the project 
* Copy the PS2exe.exe file from build to the desired folder
* Run the executable with available parameters.

## Script.ps1 is a powershell script that describes the behavior of the executable.

#Dependencies
WinRAR.exe 
 

Provided Parameters are optional
# Parameters 
	Source : use root folder path to archive, default is current directory
	ExcludeFileTypes: use extension type of files to exclude, default is null
	ExcludeFile: use file need to be excluded from included folder
	ExcludeFolder : use folder need to be excluded from included folder
	IncludeFolders: use additional folders to include in archive
	IncludeFiles: use additional files with path to include in archive
	Destination: use destination to set path of sfx archive
	rarfile: use WinRAR.exe file with full path
	UseFile: Use xml file to feed all contents

# EXAMPLE
	./PS2exe
# EXAMPLE
	./PS2exe source="c:\patchFolder" 
		ExcludeFileTypes=".exe" 
		ExcludeFile="somefile" 
		ExcludeFolder="somefolder"
		IncludeFolders="somefolder"
		IncludeFiles="somefiles"
		Destination="path\to\patch.sfx"
		rarfile="c:\Program files\WinRAR\WinRAR.exe"