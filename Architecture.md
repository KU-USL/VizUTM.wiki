# Foundation
This project is built on top of the [**OpenUTM**](https://openutm.net/) stack, an open-source UTM (UAS Traffic Management) platform that provides:
- **Flight Passport**: Authentication and access control (OAuth 2–based)
- **Flight Spotlight**: Frontend for airspace visualization and flight planning
- **Flight Blender/Argon**: Backend UTM services, data aggregation, geofencing, and telemetry handling

For details on OpenUTM itself, see the official OpenUTM documentation. Flight Blender is the current fork of Argon. VizUTM was developed with Argon, and so continues to reference the backend as such for now. 

# Architecture Overview
<img width="835" height="332" alt="GeneralWorkflow drawio" src="https://github.com/user-attachments/assets/c0f8e52e-5f48-40e6-9760-9abfd4505e9d" />

VizUTM focuses on providing Digital Twins for three core UTM concepts: Geofences, Flight declarations, and Remote ID (RID). The common end-to-end workflow for the digital twins can be summarized in five steps:
1. Retrieve data from the Argon backend (Flight Blender fork). ([[Detailed Implementation|Implementation#Data Fetching from Argon]])
2. Parse the Argon data into VizUTM’s internal data structures. ([[Detailed Implementation|Implementation#Managers and Parsing Data]])
3. Convert geodetic coordinates (latitude, longitude, altitude) to Cartesian coordinates. ([[Detailed Implementation|Implementation#Coordinate Conversion]])
4. Generate the corresponding 3D model (mesh). ([[Detailed Implementation|Implementation#Mesh Generation]])
5. Place the generated model into the 3D scene. ([[Detailed Implementation|Implementation#Placing the Models into the World]])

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