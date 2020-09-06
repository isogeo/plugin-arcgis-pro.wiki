# Improvements


## Need to know before
- It's important to know that Isogeo ArcGis Pro Add-In was made in a really short time (4 months, including fix of bugs, and request of Isogeo to modify/add feature although sometimes Add-In architecture wasn't made for it).
- Although it use some logics of Isogeo ArcMap Add-In, it also asked to be adapt to work inside ArcGis Pro, but also to be compatible to WPF technology, and also be up-to-date with current practices.
  - Code of Isogeo ArcMap Add-In isn't that bad, but needed an important rework inside ArcGis Pro Add-In to be okay with current standard.
    - Intern logic of visual controls from ArcMap plugin were still pretty goods.

## Upgrades / Fix / Modifications

- Asynchronous
  - It will boost fluidity/speed of Isogeo ArcGis Pro software a lot
  - Hadn't time to do it, wasn't a command of Isogeo company, and company wanted to wait before future upgrade (after V1.0)
- RestFunctions
  - This part is a mix of old and new code, with somes good elements inside new and old code, but also bad elements inside new and old code
    - Need a remake of this class in the future for a better maintainability
- Filter
  - Filter and inherited classes break MVVM Pattern :
    - They own a reference on Variables, which include RestFunctions (necessary to make a notify)
      - A model is just a model, logic should be instead inside a modelView
- Isogeo.Models
  - Because of filter necessary, authentication pop-up settings, and other things, it make a lot of problems with dependencies, and so It was finally an obligation that Network and others elements were incorporate to Isogeo.Models
    - Theses elements shouldn't be inside Isogeo.Models, so, problems of architecture should be fix, then, theses elements could go to good existing project (or new project if logic, like Isogeo.Network for RestFunctions)
- Variables
  - Variable is a singleton from previous architecture (Isogeo ArcMap AddIn)
  - It was progressively reduce from architecture, but still exists, should be important to continue to work about it
- Mediator
  - currently, Mediator implementation (mediator pattern) is basic
    - Could be interesting to upgrade it
- Make and use a C# Isogeo API SDK library for Isogeo ArcGis Pro Add-In
- Continue to improve architecture
- Improve metadata visuals
  - Didn't had time to do it better, (iso-fonctional with Isogeo ArcMap Add-In, this metadata pop-up is just functional), maybe in a future freelance mission
