# ATTENTION!!! This page is under construction. The information contained herein may be out of date!!!

GameCube Backup Manager primarily a library with many features and options with many more to be added.

This documentation is to reflect how the supplied program (gcbm[.exe]) should function. Please raise an issue if the app does not conform to this documentation and it will be bug fixed or the documentation updated.

## Setup

GameCube Backup Manager is written in C# on .NET Framework 4.6. To run it the host operating system requires the runtime environment. This can be downloaded here https://www.microsoft.com/pt-br/download/details.aspx?id=48137.

The program stores its settings inside an INI file. This file can be edited manually (if necessary), however, it is always recommended to use the configuration screen available in the program.

Running the gcbm[.exe] app for the first time with the default config should print a basic usage message. This is great as it means it's working, however it needs input to process.

This page shows the options available in the INI file. Summarized below:

## Identification Header [GCBM]

| Setting | Description | 
| ------- | ----------- |
| Language | Current program language. |
| TranslatedBy | Person responsible for the translation. |
| TranslatorContact | Email to contact the translator. |
| LastUpdated | Release date of the current version of the program. |
| ProgVersion | Current version of the program. |

## Main Configuration [GENERAL]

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

## Miscellaneous Configuration [SEVERAL]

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

## Transfer Settings [TRANSFERSYSTEM]

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
| FST | False | |
| ScrubFlushSD | False | |
| ScrubAlign | | |
| ScrubFormat | DiscEx | |
| ScrubFormatIndex | 1 | |
| Wipe | False | |
| XCopy | True | |

## Cover Settings [COVERS]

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

## Title Settings [TITLES]

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
| GameCustomTitles | False | |
| GameTdbTitles | False | |
| GameInternalName | False | |
| GameXmlName | True | |
| LocationTitles | %APP%\titles.txt | |
| LocationCustomTitles | %APP%\custom-titles.txt | |
| TitleLanguage | 0 | |

## Updates Settings [UPDATES]

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
| UpdateVerifyStart | False | Enables checking for new updates while the program is running. |
| UpdateBetaChannel | False | Enables checking for new updates in the Beta channel while the program is running. |
| UpdateFileLog | False | Writes the changes made by the update to the log file. |
| UpdateServerProxy | False | Enables the use of a proxy server to connect to the internet. |
| ServerProxy | - | Proxy server address. |
| UserProxy | - | Proxy server user. |
| PassProxy | - | Proxy server password. |
| VerificationInterval | 0 | Sets the interval for polling for updates. The available values are: **(0) 5 minutes**, **(1) 10 minutes**, **(2) 15 minutes**, **(3) 30 minutes**, **(4) 1 hour**, **(5) 2 hours**, **(6) 3 hours**, **(7) 4 hours** |

## Log Settings [MANAGERLOG]

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
| LogLevel | 0 | Defines the level of detail for LOG records. The available values are: **Informative (0)**, with some details. **Summarized (1)**, without details. **Complete (2)**, Complete, lots of information, recommended for developers.
| LogSystemConsole | False | Displays error data in the terminal window. |
| LogDebugConsole | False | Displays debug data in the terminal window. |
| LogWindow | False | Displays the operations data in the LOG window. |
| LogFile | True | Writes the LOG window data to a file (gcbm.log). |

## Language Settings [LANGUAGE]

| Setting | Standard Value | Description | 
| ------- | -------------- | ----------- |
| ConfigLanguage | 0 | Defines which language will be used by the program. The default language is Brazilian Portuguese. |