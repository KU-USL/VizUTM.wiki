# Geofence

## Description

`Geofence` is a `MonoBehaviour` representing a single geofenced volume:

- Parses Argon geofence GeoJSON.
- Converts latitude/longitude into local coordinates.
- Generates a 3D prism mesh.
- Places it in the world using Cesium.

Typically created by `GeofenceManager` rather than manually.

## Supporting Types

### `enum GeoJSONGeometryType`

Represents the GeoJSON geometry type, e.g.:

- `Polygon`
- `MultiPolygon`
- etc.

(Exact enum members should match your implementation.)

## Public Fields

- `public MeshFilter meshFilter;`  
- `public MeshRenderer meshRenderer;`  
- `public MeshCollider meshCollider;`  

Unity components used for rendering and collision.

- `public Guid id;`  
  Unique geofence identifier from the backend.

- `public string type;`  
  Root GeoJSON `type`.

- `public string featureType;`  
  GeoJSON feature `type`.

- `public GeoJSONGeometryType geometryType;`  
  Parsed geometry type.

- `public List<(double lat, double lon)> coordinates;`  
  Vertex coordinates in (latitude, longitude).

- `public float upperLimit;`  
- `public float lowerLimit;`  

Altitude limits in meters.

- `public List<Vector2> polygon = new List<Vector2>();`  
  2D footprint in local coordinates, used for mesh generation.

- `public float height;`  
  Height of the geofence (`upperLimit - lowerLimit`).

- `public static GameObject cesiumGeoreference;`  
  Shared reference to the `CesiumGeoreference` in the scene.

## Overrides

### `public override string ToString()`

Returns a human-readable summary of the geofence, including ID and altitude limits.

## Static Factory

### `public static GameObject SpawnGeofence(JSONNode rawGeoFence, string uuid)`

Creates and initializes a geofence GameObject from GeoJSON.

Typical steps:

1. Create a new GameObject (e.g. `"Geofence"`).
2. Add `Geofence`, `MeshFilter`, `MeshRenderer`, `MeshCollider`.
3. Parse the GeoJSON via an internal parser.
4. Convert coordinates to local polygon.
5. Generate a mesh and assign it to `meshFilter` and `meshCollider`.
6. Assign material (e.g. from `Resources`).
7. Set `id` from `uuid`.
8. Attach to `CesiumGeoreference` and add a `CesiumGlobeAnchor`.
9. Name the object something like `"Geofence <id>"`.
10. Return the GameObject.

## Public Methods

### `public void GeofenceUpdate(JSONNode rawGeoFence)`

Updates this geofence in place:

- Re-parses the GeoJSON.
- If geometry or altitude changed, regenerates the mesh and updates placement.
- Used when updated geofence data is received from Argon.

## Internal Behaviour (Typical)

The following methods are likely internal/private but important for understanding the behaviour:

- Parsing:
  - Parse `type`, `geometryType`, coordinates, and altitude limits from the GeoJSON.

- Coordinate conversion:
  - Use a local tangent plane converter (e.g. from `NavigationToolkit`) to map lat/lon into local X/Z coordinates.
  - Fill `polygon` and compute `height`.

- Placement:
  - Parent under `CesiumGeoreference`.
  - Add `CesiumGlobeAnchor` and set `longitudeLatitudeHeight` from the first coordinate and altitude limits.

- Mesh generation:
  - Ensure polygon winding is CCW (using a signed area function).
  - Build a prism mesh for the volume.
  - Assign to `meshFilter.sharedMesh` and `meshCollider.sharedMesh`.

## Usage Example

    // Spawn from JSON
    var node = JSON.Parse(response);
    var geofenceJson = node["results"][0]["raw_geo_fence"];
    var id = node["results"][0]["id"];

    GameObject geofenceGO = Geofence.SpawnGeofence(geofenceJson, id);

    // Later update:
    geofenceGO.GetComponent<Geofence>().GeofenceUpdate(updatedGeoFenceJson);