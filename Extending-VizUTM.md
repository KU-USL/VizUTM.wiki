# Expanding Endpoint and Backend Support
Fundamentally, you need to know how to make the API call from Unity and how to parse and process the data. [[ArgonAPI]] contains the coroutines for API calls to the UTM backend. You can use the existing functions to expand endpoint support or extend them to support another backend.

# Parsing and Processing
Once you implement the endpoint, you need to figure out how and where you are going to parse it, and once parsed, you need to figure out how you will process it. 

# Modifying Visualizations
For mesh generation to working in Unity, you need to generate the indivudal traingles with the winding data. We have currently implemented it usign fan triangulation but eventually plan on moving to [Burst Triangulator](https://andywiecko.github.io/BurstTriangulator/manual/).

# Implementing Custom Behaviors
VizUTM is primarily meant to act as an interface between Unity and the UTM backend. You are expected to build the functionality required to make those digital twins usable for a Unity application. An example would be [Argonium](https://github.com/KU-USL/Argonium).

# Changing Geodetic Placement Logic
VizUTM uses [Cesium for Unity](https://cesium.com/platform/cesium-for-unity/) to handle geospatial placement, but Cesium is not always suitable for every project. For example, Cesium has only recently introduced the possibility of [WebGL builds in Unity](https://github.com/CesiumGS/cesium-unity/blob/main/Documentation~/supported-platforms.md#web-web).

To avoid tightly coupling VizUTM to Cesium (or any specific plugin), the world-placement logic is abstracted so that different positioning systems can be integrated or swapped. You can write your own implementation for the world placement logic and then modify the function `WorldPlacementHandler()` in [Geofence](https://github.com/KU-USL/VizUTM/blob/main/Runtime/Scripts/Geofence.cs#L199), [Flight Declaration](https://github.com/KU-USL/VizUTM/blob/main/Runtime/Scripts/FlightDeclaration.cs#L242), and [RID](https://github.com/KU-USL/VizUTM/blob/main/Runtime/Scripts/RID.cs#L60) with your custom logic for choosing between them. 

Large-scale geospatial scenes also introduce **floating-point precision** issues, because Unity uses `float` for its transform coordinates. For global or wide-area missions, this precision is not sufficient. Solutions such as Cesium (or [other high-precision frameworks](https://github.com/Unity-Technologies/com.unity.gis.high-precision-framework)) address this by using double-precision coordinates internally and shifting the origin dynamically, then converting back to Unity’s `float` space near the area of interest. For small, local scenes, native Unity coordinates may be adequate; for larger areas, a high-precision/origin-shifting approach is recommended.
