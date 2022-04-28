# ATTENTION!!! This page is under construction. The information contained herein may be out of date!!!

GameCube Backup Manager primarily a library with many features and options with many more to be added.

This documentation is to reflect how the supplied program (gcbm[.exe]) should function. Please raise an issue if the app does not conform to this documentation and it will be bug fixed or the documentation updated.

## Setup

GameCube Backup Manager is written in C# on .NET Framework 4.6. To run it the host operating system requires the runtime environment. This can be downloaded here https://www.microsoft.com/pt-br/download/details.aspx?id=48137.

The program stores its settings inside an INI file. This file can be edited manually (if necessary), however, it is always recommended to use the configuration screen available in the program.

Running the gcbm[.exe] app for the first time with the default config should print a basic usage message. This is great as it means it's working, however it needs input to process.

This page shows the options available in the INI file. Summarized below:

## Identification Header

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
| Language=Portuguese
| TranslatedBy=Laete Meireles
| TranslatorContact=laetemn@hotmail.com
| LastUpdated=22/04/2022
| ProgVersion=2.4.1.0

## Main Configuration

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
| DiscClean=True
| DiscDelete=False
| ExtractZip=False
| Extract7z=False
| ExtractRar=False
| ExtractBZip2=False
| ExtractSplitFile=False
| ExtractNwb=False
| FileSize=0
| TemporaryFolder=C:\Program Files\gcbm\temp



| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
AppointmentStyle=0
CheckMD5=False
CheckSHA1=False
CheckNotify=True
NetVerify=True
RecursiveMode=True
SupportNkit=False
TemporaryBuffer=False
WindowMaximized=False
Welcome=False
Screensaver=False
LoadDatabase=False
MultipleInstances=False

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
[TRANSFERSYSTEM]
FST=False
ScrubFlushSD=False
ScrubAlign=0
ScrubFormat=DiscEx
ScrubFormatIndex=1
Wipe=False
XCopy=True

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
[COVERS]
DeleteCovers=False
CoverRecursiveSearch=False
TransferCovers=False
WiiFlowCoverUSBLoader=False
GXCoverUSBLoader=True
CoverDirectoryCache=C:\Program Files\gcbm\covers\cache
GXCoverDirectoryDisc=
GXCoverDirectory2D=
GXCoverDirectory3D=
GXCoverDirectoryFull=

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
[TITLES]
GameCustomTitles=False
GameTdbTitles=False
GameInternalName=False
GameXmlName=True
LocationTitles=%APP%\titles.txt
LocationCustomTitles=%APP%\custom-titles.txt
TitleLanguage=0

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
[UPDATES]
UpdateVerifyStart=True
UpdateBetaChannel=False
UpdateFileLog=False
UpdateServerProxy=False
ServerProxy=
UserProxy=
PassProxy=
VerificationInterval=0

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
[MANAGERLOG]
LogLevel=0
LogSystemConsole=False
LogDebugConsole=False
LogWindow=False
LogFile=True

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
[LANGUAGE]
ConfigLanguage=0
