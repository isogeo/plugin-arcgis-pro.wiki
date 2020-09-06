# Presentation and history

## General information

Isogeo ArcGis Pro Add-In is a project started at end of November 2019 by [Vianney Doleans](https://github.com/VianneyDoleans) ([early conception](https://github.com/isogeo/plugin-arcgis-pro/tree/master/Old%20Versions/v0.0.0.1/)).
This Add-In is based on [Isogeo ArcMap plugin](https://github.com/isogeo/plugin-arcmap).  
Goal was to have a product behind [Isogeo qgis plugin](https://github.com/isogeo/isogeo-plugin-qgis) and [Isogeo ArcMap plugin](https://github.com/isogeo/plugin-arcmap) in term of user experience for ArcGis Pro software in very short period of time.  
Isogeo ArcGis Pro Add-In V1.0 was finally made by [Vianney Doleans](https://github.com/VianneyDoleans) on a freelance mission (4 months).

### About me

My name is Vianney Doleans, an ex-Developer of Isogeo Company (Back-end, 6 months part-time). During my internship I mainly did from scratch : DevOps, hosting redesign (App Service, Azure, cloud), understanding and documentation of Isogeo API (loss of knowledge, API had never been documented before I arrived). And obviously, maintenance.

In this wiki, I will explain you how to build and develop Isogeo ArcGis Pro Add-In.

## Technologies
- C#
- [.NET 4.8](https://dotnet.microsoft.com/download/dotnet-framework/net48)
- [WPF](https://docs.microsoft.com/fr-fr/visualstudio/designers/getting-started-with-wpf?view=vs-2019)
- [ArcGis Pro SDK 2.5](https://github.com/Esri/arcgis-pro-sdk)

## History

[ArcGis Pro](https://www.esrifrance.fr/arcgis-pro-overview.aspx) is the current main software of [Esri](https://www.esrifrance.fr/), replacing [ArcMap](https://desktop.arcgis.com/fr/arcmap/) (ArcGis Desktop).  
Isogeo have to be present in leading softwares. That's why Isogeo ArcGis Pro Add-In was created.

I did the basic conception of Isogeo ArcGis Pro Add-In during my internship at Isogeo (How to cut the projet, from scratch or not, make a common library for ArcMap and ArcGis Pro or not, etc.), and started the early development.  
At the end of my internship, I proposed to Isogeo to do it as freelance, since I've experience on software development (WPF, Qt, JavaFX, etc.)).

- Development of Isogeo ArcGis Pro Add-In began on 19/03/20 and finished on 23/07/20 (version 0.8.0), followed by a maintenance of 3 months.
- 13 versions of this Add-In were published during this period
- First version (0.0.1) was presented on 12/06/20
- Early development was started on ArcGis Pro 2.4 / .NET 4.6.1, but quickly replaced by ArcGis Pro 2.5 / .NET 4.8

## Presentation

- Isogeo ArcGis Pro Add-In is based on Isogeo ArcMap Add-In
  - Since Isogeo ArcMap Add-In is made in C# / Winform, elements were taken from original project to do ArcGis Pro Isogeo Add-In (C# / WPF).
- Decison was taken to mostly redo architecture 1 month after the beginning of freelance development (V1.0).
  - It involved integration of MVVM Pattern, Data binding, Mediator pattern, modularization of the solution (Add-In, Language, Map, Models, Resources, Utils, MVVMPattern), reduction of the power/range of Singleton object ``Variables`` (Couldn't totally remove it in this short time) and rework functioning of many elements.
  - Architecture isn't perfect, but much better than before.
  - Majors features of Isogeo API are presents on this ArcGis Pro Add-In
