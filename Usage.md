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
| Language | Portuguese | Current program language. |
| TranslatedBy | Laete Meireles | Person responsible for the translation. |
| TranslatorContact | laetemn@hotmail.com | Email to contact the translator. |
| LastUpdated | Release Date | Release date of the current version of the program. |
| ProgVersion | Program Version | Current version of the program. |

## Main Configuration

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
| DiscClean | True | |
| DiscDelete | False | |
| ExtractZip | False | |
| Extract7z | False | |
| ExtractRar | False | |
| ExtractBZip2 | False | |
| ExtractSplitFile | False | |
| ExtractNwb | False | |
| FileSize | 0 | |
| TemporaryFolder | | |

## Miscellaneous Configuration

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
| AppointmentStyle | 0 | |
| CheckMD5 | False | |
| CheckSHA1 | False | |
| CheckNotify | True | |
| NetVerify | True | |
| RecursiveMode | True | |
| SupportNkit | False | |
| TemporaryBuffer | | |
| WindowMaximized | False | |
| Welcome | False | |
| Screensaver | False | |
| LoadDatabase | False | |
| MultipleInstances | False | |

## Transfer Settings

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
| FST | False | |
| ScrubFlushSD | False | |
| ScrubAlign | | |
| ScrubFormat | DiscEx | |
| ScrubFormatIndex | 1 | |
| Wipe | False | |
| XCopy | True | |

## Cover Settings

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
| DeleteCovers | False | |
| CoverRecursiveSearch | False | |
| TransferCovers |  | |
| WiiFlowCoverUSBLoader | False | |
| GXCoverUSBLoader | True | |
| CoverDirectoryCache | | | 
| GXCoverDirectoryDisc | | |
| GXCoverDirectory2D | | |
| GXCoverDirectory3D | | |
| GXCoverDirectoryFull | | |

## Title Settings

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
| GameCustomTitles | False | |
| GameTdbTitles | False | |
| GameInternalName | False | |
| GameXmlName | True | |
| LocationTitles | %APP%\titles.txt | |
| LocationCustomTitles | %APP%\custom-titles.txt | |
| TitleLanguage | 0 | |

## Updates Settings

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
| UpdateVerifyStart | True | |
| UpdateBetaChannel | False | |
| UpdateFileLog | False | |
| UpdateServerProxy | False | |
| ServerProxy | | |
| UserProxy | | |
| PassProxy | | |
| VerificationInterval=0 | |

## Log Settings

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
| LogLevel | 0 | |
| LogSystemConsole | False | |
| LogDebugConsole | False | |
| LogWindow | False | |
| LogFile | True | |

## Language Settings

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
| ConfigLanguage | 0 | |