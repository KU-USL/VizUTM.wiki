# FlightDeclaration

## Description

`FlightDeclaration` is a `MonoBehaviour` representing a single flight declaration:

- Stores declaration metadata (time window, altitudes, approval info).
- Parses the declared trajectory geometry from Argon.
- Converts lat/lon into local coordinates.
- Uses Unity splines to visualize the path and buffers (“cylinders” and/or “cake slices”).
- Places the declaration in Cesium space via a globe anchor.

## Static Fields

- `public static bool enableCylinderBuffer;`  
  Controls which buffer visualization is shown:
  - When `true`, enables outer cylinders and hides slice volumes.
  - When `false`, hides outer cylinders and keeps slice volumes visible.

- `public static GameObject cesiumGeoreference;`  
  Shared reference to the `CesiumGeoreference` object.

## Public Fields (Data)

- `public string type;`  
  GeoJSON root `type`.

- `public string featureType;`  
  GeoJSON feature `type`.

- `public GeoJSONGeometryType geometryType;`  
  Parsed geometry type.

- `public List<(double lat, double lon)> coordinates;`  
  Flight path coordinates.

- `public List<(double lat, double lon)> bounds;`  
  Bounding box for the declaration.

- `public float minAltitude;`  
- `public float maxAltitude;`  

- `public DateTime startDateTime;`  
- `public DateTime endDateTime;`  

- `public bool isApproved;`  
- `public string originatingParty;`  
- `public int typeOfOperation;`  
- `public int state;`  
- `public string approvedBy;`  
- `public string submittedBy;`  

- `public Guid id;`  
  Unique declaration ID.

## Public Fields (Visualization)

- `public GameObject outerSpline;`  
- `public GameObject innerSpline;`  

- `public List<Vector2> splinePoints = new List<Vector2>();`  
  Local path points in 2D (used to build splines).

- `public List<List<Vector2>> polygons = new List<List<Vector2>>();`  
  Polygons for “cake slice” volumes.

(Other spline containers, mesh renderers, colliders, etc. are internal implementation details.)

## Overrides

### `public override string ToString()`

Returns a summary of the declaration, including ID, altitudes, time window, and approval info.

## Static Factory

### `public static GameObject SpawnFlightDeclaration(JSONNode flightDeclarationJSON)`

Creates and initializes a `FlightDeclaration` GameObject.

Typical steps:

1. Create a new GameObject (e.g. `"FlightDeclaration"`).
2. Set its layer (e.g. `"FlightDeclaration"`).
3. Add `FlightDeclaration` component.
4. Call:
   - `Parser(flightDeclarationJSON)`
   - `CoordinateBasicConvertor()`
   - `FlightDeclarationVisualizer()`
   - `AssignMaterial()`
5. Ensure `cesiumGeoreference` is set and call `WorldPlacementHandler()`.
6. Rename to `"Flight Declaration <id>"`.
7. Return the GameObject.

## Public Methods

### `public void FlightDeclarationUpdate(JSONNode flightDeclarationJSON)`

Updates an existing declaration:

- Re-parses JSON via `Parser`.
- Compares old coordinates/altitudes to new ones.
- If changed, destroys existing visualization children and re-runs:
  - `CoordinateBasicConvertor()`
  - `FlightDeclarationVisualizer()`
  - `AssignMaterial()`
  - `WorldPlacementHandler()`

### `public static List<(double lat, double lon)> ParseLongLatString(string input)`

Parses a `lon,lat,lon,lat,...` string into a list of `(lat, lon)` tuples.

## Internal Behaviour (Typical)

Parsing:

- Reads fields such as:
  - `originating_party`
  - `type_of_operation`
  - `state`
  - `is_approved`
  - `start_datetime`
  - `end_datetime`
  - `bounds`
  - `approved_by`
  - `submitted_by`
- Extracts flight declaration GeoJSON and fills `type`, `featureType`, `geometryType`, `coordinates`, `minAltitude`, `maxAltitude`.

Coordinate conversion:

- Uses a local tangent plane converter to:
  - Choose an origin from the first coordinate.
  - Convert all lat/lon into 2D local coordinates (`splinePoints`).

Placement:

- Parents under `CesiumGeoreference`.
- Adds `CesiumGlobeAnchor`.
- Sets `longitudeLatitudeHeight` using longitude, latitude, and mid-altitude.

Visualization (splines):

- Creates `outerSpline` and `innerSpline` GameObjects.
- Builds `SplineContainer`-based splines from `splinePoints`.
- Extrudes meshes for the outer buffer and inner path.
- Adds colliders, sets layers.
- Shows/hides outer cylinders based on `enableCylinderBuffer`.

Visualization (cake slices):

- For each path segment:
  - Computes a rectangle around the segment with configurable buffer width and length.
  - Stores polygons and uses a mesh generator to create volumetric “slices”.
  - Adds them as child GameObjects with a dedicated material (e.g. `TransparentPurple`).

## Usage Example

    foreach (var node in JSON.Parse(response)["results"].AsArray)
    {
        GameObject fdGO = FlightDeclaration.SpawnFlightDeclaration(node);
    }