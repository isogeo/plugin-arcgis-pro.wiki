# Installation and compilation (Developer Guide)

## Prerequisites

- [Visual Studio 2019 or +](https://visualstudio.microsoft.com)
- [.NET Framework 6](https://dotnet.microsoft.com/en-us/download/dotnet/6.0)
- Valid ArcGis Pro licence
- [ArcGis Pro 3.0](https://pro.arcgis.com/fr/pro-app/get-started/install-and-sign-in-to-arcgis-pro.htm)
  - During installation, specify "All Users", if not, you will have to change all ESRI dependencies inside solution folder for each projects (Isoge.Addin, Isogeo.Models, Isogeo.Language, etc.)
  - Installation of ArcGis Pro **MUST** be on ``C:\`` hard disk, default path selected by installer, if not, you will have to change all ESRI dependencies inside solution folder for each projects (Isoge.Addin, Isogeo.Models, Isogeo.Language, etc.).
  - **Don't push theses modifications on GitHub, because paths will only work for your desktop.**

## Install SDK templates

- Open Visual Studio
- Go to Extensions > Manage extensions
  - Download "ArcGis Pro SDK for .NET" and "ArcGis Pro SDK for .NET (Utilities)" (created by ArcGis Pro SDK Team)
  - Restart Visual Studio
  - Official ArcGis Pro SDK documentation to install [here](https://github.com/Esri/arcgis-pro-sdk/wiki/ProGuide-Installation-and-Upgrade)
- Other option : you can find "ArcGIS Pro SDK for .NET" file inside [My Esri](https://my.esri.com/#/downloads/ArcGIS%20Pro/2.5) page (same place as where you found the installer for ArcGis Pro, scroll to see it).
  - Theoretically, You have to take ArcGIS Pro SDK for .NET version relative to current Isogeo ArcGis Pro AddIn version
- Other option : [ArcGIS Pro SDK for .NET](https://github.com/Esri/arcgis-pro-sdk/) release on GitHub

## To go further (ArcGis Pro NuGet SDK)

- Since ArcGis Pro 2.X, it's possible to use ArcGis Pro SDK by NuGet installation.
  - You can find explation about the process in this [ESRI documentation](https://github.com/esri/arcgis-pro-sdk/wiki/ProGuide-ArcGIS-Pro-Extensions-NuGet#install-instructions).
  - The explanation for this method were never applied for the development of this plugin, as the solution was not considered to be complete at the start of this project, so no further explanations can be currently given in this wiki.

## Compilation

  - Open Visual Studio
  - Load Isogeo ArcGis Pro solution
  - Right click on Solution inside your Visual Studio file explorer, then select ``Build Solution``
  - If no error, you can find Isogeo Add-In installer inside ``AddIn\bin\Release`` or ``AddIn\bin\Debug`` (depending of configuration selected before compilation).
    - Add-In installer file is **Isogeo.AddIn.esriAddinX**
