# Foundation
This project is built on top of the **OpenUTM** stack, an open-source UTM (UAS Traffic Management) platform that provides:
- **Flight Passport**: Authentication and access control (OAuth 2–based)
- **Flight Spotlight**: Frontend for airspace visualization and flight planning
- **Flight Blender/Argon**: Backend UTM services, data aggregation, geofencing, and telemetry handling

For details on OpenUTM itself, see the official OpenUTM documentation. Flight Blender is the current fork of Argon. VizUTM was developed with Argon, and so continues to reference the backend as such for now. 

# Architecture Overview
<img width="835" height="332" alt="GeneralWorkflow drawio" src="https://github.com/user-attachments/assets/c0f8e52e-5f48-40e6-9760-9abfd4505e9d" />

VizUTM focuses on providing Digital Twins for three core UTM concepts: Geofences, Flight declarations, and Remote ID (RID). The common end-to-end workflow for the digital twins can be summarized in five steps:
1. Retrieve data from the Argon backend (Flight Blender fork).
2. Parse the Argon data into VizUTM’s internal data structures.
3. Convert geodetic coordinates (latitude, longitude, altitude) to Cartesian coordinates.
4. Generate the corresponding 3D model (mesh).
5. Place the generated model into the 3D scene.

VizUTM defines dedicated classes for the three object types. Each of these object types is managed by a corresponding *manager* component that:
- Maintains a list of all active instances.
- Communicates with Argon to fetch and synchronize data.
- Creates, updates, or removes instances to stay in sync with the backend in (near) real time.

Individual object instances are responsible for their own visualization. Each instance parses its associated data payload, extracts relevant properties, and renders itself accordingly in the 3D scene.

Most 3D engines operate in a **Cartesian coordinate system**, while UTM data (geofences, trajectories, etc.) is typically provided in **geodetic coordinates**. VizUTM therefore:
1. Converts geodetic coordinates to Cartesian coordinates for mesh generation.
2. Uses the resulting Cartesian coordinates to:
   - Build the 3D geometry (mesh) of each entity.
   - Position and orient the entity correctly in the scene.

# Implementation
<img width="807" height="717" alt="DetailedWorkflow_Backup drawio" src="https://github.com/user-attachments/assets/cf793404-b2dd-444a-bbee-9d980cd5a8f9" />

## Data Fetching from Argon
Argon exposes a REST API that VizUTM uses to retrieve UTM data. In this project we rely on three main endpoints:
- **Get All Geofences**
- **Get All Flight Declarations**
- **Get All RIDs**

Each endpoint returns a list of objects in **JSON** format. Geospatial fields use **GeoJSON** where applicable.

Access to the Argon API is protected. Before calling any Argon endpoint, VizUTM must request an access token from **Flight Passport** using OAuth 2 (client credentials flow). [[AccessTokenManager]] handles:
  - Requesting an access token using the client ID and client secret.
  - Refreshing the token when it expires.
This flow was used as it was designed for machine-to-machine communication and does not require a username or password. All API-related configuration (base URLs, endpoints, credentials, etc.) is stored in the [[APIEnv]] class to avoid hardcoding values in the codebase. 

As API requests can be slow and Unity must remain responsive, all calls to the Argon API are made **asynchronously**. Unity does not use the standard C# `async/await` model for its main loop; instead, it relies on **coroutines**. To simplify this, the [[ArgonAPI]] class provides a Unity-friendly integration layer. It wraps coroutine-based API calls and exposes a cleaner interface for the rest of the project, reducing the complexity of dealing with coroutines directly across multiple classes and improving maintainability.

## Managers and Parsing Data
VizUTM defines a dedicated manager class for each data type (geofences, flight declarations, and RIDs). Each manager:
- Requests data from the backend via [[ArgonAPI]].
- Parses the JSON response into internal data structures.
- Maintains the set of active objects in the scene.

Unity’s built-in `JsonUtility` has limitations (especially with arrays and dynamic structures), so VizUTM uses [SimpleJSON](https://github.com/Bunny83/SimpleJSON) for more flexible parsing. SimpleJSON allows direct access to JSON fields without predefined C# classes. Managers parse the API response into a collection of items and then use type-specific parser functions to create the corresponding objects.

Managers provide two update modes:
- **LoadAll** – Fetches data once from the backend and displays it. This is useful for static content and for developing or debugging visualizations.
- **UpdateLoop** – Uses a coroutine to periodically fetch data and refresh the scene.

`UpdateLoop` keeps the visualization synchronized with the backend by:
1. Fetching the latest list of objects from the API.
2. Comparing it with the currently instantiated objects.
3. Creating new objects, updating existing ones, and removing objects that are no longer present in the API response.

To support frequent updates and better scalability, managers use `HashSet`-based lookups to avoid expensive repeated list searches.

## Coordinate Conversion
Each geofence, flight declaration, and RID object is defined in **geodetic coordinates** (latitude, longitude, altitude) derived from GeoJSON geometry or position fields. These geodetic coordinates are appropriate for Earth-referenced positioning, but Unity uses a **Cartesian** coordinate system with orthogonal axes, so the values must be transformed before rendering.

To generate 3D models, VizUTM requires the vertices of each shape in Cartesian space. The conversion workflow is:
1. Read vertex coordinates from GeoJSON (geodetic frame).
2. Convert geodetic coordinates to **ECEF** (Earth-Centered, Earth-Fixed).
3. Convert ECEF coordinates to **ENU** (East–North–Up) / Local Tangent Plane coordinates relative to a chosen origin.
4. Use the resulting ENU coordinates as the vertices for mesh generation and object placement in Unity.

Coordinate transformations are implemented using the third-party C# library [NavigationToolkit](https://github.com/megedsh/NavigationToolkit), which provides:
- Data types for geodetic, ECEF, and ENU coordinates.
- Standard conversion routines between these coordinate systems.

The final ENU coordinates define a consistent local Cartesian frame in which all vertices are expressed relative to the selected origin.

## Mesh Generation
GeoJSON provides a 2D representation of objects (vertices in geodetic coordinates). For visualization in Unity, VizUTM must construct full 3D meshes from this data. Unity meshes require:
- A list of **vertices** (positions in Cartesian space)
- A list of **triangles** (indices into the vertex list)
- A consistent **winding order** so that backface culling works correctly

VizUTM uses **fan triangulation** for simple convex polygons. This method is efficient and sufficient for our use case, where geofences and related shapes are convex. A signed-area check is used to validate and correct vertex winding. Once the mesh is built, it is assigned to the corresponding instance and materials are applied to achieve the final appearance.

### Geofences
Geofences are provided as polygons in GeoJSON, with properties specifying:
- **Lower limit** (base altitude)
- **Upper limit** (top altitude)

The mesh generation process for geofences is:
1. Read the polygon vertices from GeoJSON and convert them to Cartesian coordinates.
2. Create a second set of vertices by extruding the polygon vertically by the geofence height.
3. Triangulate:
   - The bottom polygon
   - The top polygon
   - The side faces formed by connecting corresponding vertices
4. Assign materials and attach the mesh to the geofence object in Unity.

### Flight Declarations
The GeoJSON for flight declarations contains:
- The **planned trajectory** (as a LineString)
- **Mission bounds** calculated by Argon

The trajectory is visualized using Unity’s **Splines** package:
1. Convert the trajectory coordinates to Cartesian space.
2. Build a spline from the trajectory points.
3. Use the `SplineExtrude` functionality to generate a visible mesh along the spline.

The mission bounds provided by Argon are not used, as they contain known issues and would introduce unnecessary geometry. Instead, VizUTM defines its own bounds:
- **Cylindrical buffer**: A configurable-radius cylinder around the trajectory, generated by extruding the spline with a fixed radius.

- **Segment-based “4D” buffer**: For each segment of the trajectory:
  - Apply a lateral buffer to generate a local volume around the segment.
  - Use the minimum and maximum altitudes from the flight declaration as vertical limits.

Although time is not explicitly encoded (no time-resolved data from the server), this segment-based volume follows the intent of ASTM’s four-dimensional operational model and is therefore referred to as a “4D buffer”.

### RID
The RID endpoint provides:
- The drone’s **identifier**
- Its **most recent position**

RID visualization is intentionally simple:
- A placeholder model is placed at the latest reported position.
- When combined with periodic API updates, the model’s position is refreshed, enabling live tracking of the drone as it moves along its mission.

Unlike geofences and flight declarations, which are relatively static, RID is primarily valuable as a **dynamic** indicator of the drone’s current location.

## Placing the Models into the World
After meshes are generated in a local Cartesian frame, they must be placed correctly in the global 3D world. VizUTM uses **Cesium for Unity** for this purpose which:
- Allows objects to be positioned directly using **geodetic coordinates**.
- Handles conversion to Unity’s **Cartesian coordinate system**.
- Manages numerical stability issues related to large world scales and floating-point precision.

The placement workflow is:
1. Use the geodetic coordinates of the first vertex of the mesh as the anchor position.
2. Attach a **Cesium Globe Anchor** component to the object and set it to that geodetic position.
3. Because all other vertices are defined relative to the first, the mesh appears at the correct geographic location in the scene.
Cesium is a practical choice for global, geospatial scenes. Other approaches or backends may be more suitable for different types of applications and are discussed separately in the project documentation.