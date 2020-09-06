# Installation and compilation (Developers Guide)

## Prerequisites

- [Visual Studio 2019 or +](https://visualstudio.microsoft.com)
- [.NET Framework 4.8](https://dotnet.microsoft.com/download/dotnet-framework/net48)
- Valid ArcGis Pro licence
- [ArcGis Pro 2.5](https://pro.arcgis.com/fr/pro-app/get-started/install-and-sign-in-to-arcgis-pro.htm)
  - During installation, specify "All Users", if not, you will have to change all ESRI dependencies inside solution folder for each projects (Isoge.Addin, Isogeo.Models, Isogeo.Language, etc.)
  - Installation of ArcGis Pro **MUST** be on ``C:\`` hard disk, default path selected by installer, if not, you will have to change all ESRI dependencies inside solution folder for each projects (Isoge.Addin, Isogeo.Models, Isogeo.Language, etc.).
  - **Don't push theses modifications on GitHub, because paths will only work for your desktop.**

## Install SDK templates

- Open Visual Studio
- Go to Extensions > Manage extensions
  - Download "ArcGis Pro SDK for .NET" and "ArcGis Pro SDK for .NET (Utilities)" (created by ArcGis Pro SDK Team)
  - Restart Visual Studio
  - Official ArcGis Pro SDK documentation to install [here](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Installation-and-Upgrade)
- Other option : you can find "ArcGIS Pro SDK for .NET" file inside [My Esri](https://my.esri.com/#/downloads/ArcGIS%20Pro/2.5) page (same place as where you found the installer for ArcGis Pro 2.5, scroll to see it).
  - Theoretically, You have to take ArcGIS Pro SDK for .NET version relative to current Isogeo ArcGis Pro AddIn version (currently 2.5)
- Other option : [ArcGIS Pro 2.5 SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/releases/tag/2.5.0.22081) release on GitHub

## To go further (ArcGis Pro NuGet SDK)

- Since ArcGis Pro 2.4 (currently 2.5), it's possible to use ArcGis Pro SDK by NuGet installation.
- At the difference to current setup, with this solution, you will not be forced to install ArcGis Pro on ``C:\`` and with **"All User"** option.
  - You can find explation about the process in this [ESRI documentation](https://github.com/esri/arcgis-pro-sdk/wiki/ProGuide-ArcGIS-Pro-Extensions-NuGet#install-instructions)
  - **However**, you will have to make modification on your **Visual Studio** specifically for ArcGis Pro Add-In development (Unacceptable in my own opinion, considering I develop others projects at same time, reason why I'm waiting a better integration from ESRI).

## Compilation

  - Open Visual Studio
  - Load Isogeo ArcGis Pro solution
  - Right click on Solution inside your Visual Studio file explorer, then select ``Build Solution``
  - If no error, you can find Isogeo Add-In installer inside ``AddIn\bin\Release`` or ``AddIn\bin\Debug`` (depending of configuration selected before compilation).
    - Add-In installer file is **Isogeo.AddIn.esriAddinX**
