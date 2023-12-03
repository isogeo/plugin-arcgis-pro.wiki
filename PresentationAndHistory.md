# Presentation and history

## General information

Isogeo ArcGis Pro Add-In is a project started at the end of November 2019 ([early conception here](https://github.com/isogeo/plugin-arcgis-pro/tree/master/Old%20Versions/v0.0.0.1/)). The original code was based on [Isogeo ArcMap plugin](https://github.com/isogeo/plugin-arcmap) (has evolved since).  
Isogeo's Goal for starting this project was to have a product between [Isogeo qgis plugin](https://github.com/isogeo/isogeo-plugin-qgis) and [Isogeo ArcMap plugin](https://github.com/isogeo/plugin-arcmap) in term of user experience for ArcGis Pro software.  
V1.0 was released at the end of 2020 after a 4-month development period made by [Vianney Doleans](https://github.com/VianneyDoleans) (former employee) on a freelance mission.  
After a maintenance period and the end of the freelance mission, Isogeo team took over the responsability for developing and maintaining the V1.  
V2.0 was released at the end of 2023 by a new mission made by [Vianney Doleans](https://github.com/VianneyDoleans).

Ps : I'm (Vianney Doleans) an ex-Developer of Isogeo Company (Back-end, 6 month part-time in 2019-2020). My passage through the company took place during the beginning of a transition phase for the back-end of the company. My achievements over this period were : realizing the first Azure Devops CI/CD version of Isogeo API, API hosting redesign (App Service, Azure, cloud), understanding and starting a documentation of this API (loss of knowledge, code legacy, API had never been documented before I arrived) and some maintenance. It was during this period that I started some development work on the ArcGis Pro Isogeo Add-In ([early conception here](https://github.com/isogeo/plugin-arcgis-pro/tree/master/Old%20Versions/v0.0.0.1/), contains screenshots). I will use the first person in the following explanations on this page and in most pages of this wiki.

## Technologies

V1 :
- C#
- [.NET 4.8](https://dotnet.microsoft.com/download/dotnet-framework/net48)
- [WPF](https://docs.microsoft.com/fr-fr/visualstudio/designers/getting-started-with-wpf?view=vs-2019)
- [ArcGis Pro SDK 2.5](https://github.com/Esri/arcgis-pro-sdk)

V2 :
- C#
- [.NET 6](https://dotnet.microsoft.com/en-us/download/dotnet/6.0)
- [WPF](https://docs.microsoft.com/fr-fr/visualstudio/designers/getting-started-with-wpf?view=vs-2019)
- [ArcGis Pro SDK 3.0](https://github.com/Esri/arcgis-pro-sdk)

## V1 Project history

[ArcGis Pro](https://www.esrifrance.fr/arcgis-pro-overview.aspx) is the current main software of [Esri](https://www.esrifrance.fr/), replacing [ArcMap](https://desktop.arcgis.com/fr/arcmap/) (ArcGis Desktop).  
Isogeo has to be present in leading softwares. That's why Isogeo ArcGis Pro Add-In was created.

I did the early conception of Isogeo ArcGis Pro Add-In during my internship at Isogeo (How to cut the projet structure, from scratch or not, make a common library for ArcMap and ArcGis Pro or not, etc.), and started the early development.  
At the end of my internship, I proposed to Isogeo company to continue and finalize it, since I've some experience on software development (WPF, Qt, JavaFX, ...) and I had already started on the first prototype in a pretty good way.

Some dates and figures about the V1 :
- Development of Isogeo ArcGis Pro Add-In began on 19/03/20 and finished on 23/07/20 (version 0.8.0), followed by a maintenance of 3 months.
- 13 versions of this Add-In were published during this period
- First version (0.0.1) was presented on 12/06/20
- Early development was started on ArcGis Pro 2.4 / .NET 4.6.1, but quickly replaced by ArcGis Pro 2.5 / .NET 4.8

## Origin of the V1 code architecture

- Isogeo ArcGis Pro Add-In began with some code & architecture from Isogeo ArcMap Add-In.
  - Since Isogeo ArcMap Add-In is made in C# / Winform, some elements were taken and readjusted from original project to do this Isogeo ArcGis Pro Add-In (C# / WPF).
- I made the decision to remodeling the architecture 1 month after the beginning of the freelance development mission.
  - It involved integration of MVVM Pattern, Data binding, Mediator pattern, modularization of the solution (Add-In, Language, Map, Models, Resources, Utils, MVVMPattern), reduction of singleton object ``Variables`` power/range (couldn't totally removed it in this short time) and rework the functioning of many elements.
  - Architecture delivered wasn't perfect, but was much better than before.
  - I made this decision because the original code based from Isogeo ArcMap plugin had major design issues : development was too tedious (mostly due to global variables get/set from everywhere at the same time, making it difficult to change anything without breaking the Add-In).
