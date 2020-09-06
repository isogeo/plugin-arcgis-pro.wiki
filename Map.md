# MapFunctions

- MapFunctions from Isogeo.Map contains fonctions and classes necessary to communicate with ArcGis Pro software (change current zoom, add data, etc).
- This object give theses public methods :


```
public static string GetFirstLayerExtend()
```
<details>
<summary>Explanation</summary>
<br>
This method is same as GetMapExtent() but with first visible Layer of active map, not used, but keep it for dev example (code)
</details>

```
public static async void SetMapExtent(string envelope)
```
<details>
<summary>Explanation</summary>
<br>
This method is used to set current extent of ArcGis Pro map. Envelope is a string composed of 4 doubles, separated by ','
</details>

```
public static string GetMapExtent()
```
<details>
<summary>Explanation</summary>
<br>
This method is used to get current extent of ArcGis Pro map. Result is a box composed of 4 doubles, separated by ',' (string)
</details>

```
public static bool AddGeoDatabaseLayer(ServiceType serviceType)
```
<details>
<summary>Explanation</summary>
<br>
This method is used to add a data of type geodatabase inside ArcGis Pro software (ARCSDE, FILEGDB).
</details>

```
public static bool AddFileLayer(ServiceType serviceType)
```
<details>
<summary>Explanation</summary>
<br>
This method is used to add a data of type "file" inside ArcGis Pro software (SHP, RASTER).
</details>

```
public static bool AddCimServiceLayer(ServiceType serviceType)
```
<details>
<summary>Explanation</summary>
<br>
This method is used to add a data of type "CIM" (data from a server) inside ArcGis Pro software (WMS, WMTS, WCS, WFS, EFS, etc.). There're a limitation for CIMService inside ArcGis Pro SDK : at differences to others types, it's not possible to my knowledge to choose a specific data from all data stored inside a server (for format starting by 'W' (WFS, WMS, etc.)). I look for it inside a lot of documentations/website etc. but find noting about it. So for CIMService, it always add all datas from the server as layers inside a group, except other formats, like EFS or EMS (EFS and EMS work as expected, no problem about them)
</details>

```
public static async void AddLayer(ServiceType serviceType)
```
<details>
<summary>Explanation</summary>
<br>
This method is used to add a data of any type inside ArcGis Pro software (currently : ARCSDE, FILEGDB, SHP, RASTER, WMS, WMTS, WCS, WFS, EMS, EFS, and possibly other formats that don't required specific treatment (like EFS AND EMS)). This method use the others specific methods to add a data inside ArcGis Pro software. It will try to find the good method, and use it.
</details>
