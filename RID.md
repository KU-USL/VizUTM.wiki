# RID

## Description

`RID` is a `MonoBehaviour` representing a single Remote ID track (drone/aircraft):

- Stores the most recent reported position.
- Places a Cesium globe anchor at that position.
- Loads and attaches a drone model prefab for visualization.

`RIDManager` is responsible for creating and updating these objects.

## Public Fields

- `public string id;`  
  Remote ID / flight identifier from the backend.

- `public LlaPosition mostRecentPosition;`  
  Latest reported position (latitude, longitude, altitude).

- `public List<LlaPosition> recentPathPositions;`  
  Reserved for storing historical positions (may be unused).

- `public GameObject droneModel;`  
  Instance of the drone model prefab.

- `public static GameObject cesiumGeoreference;`  
  Shared reference to the `CesiumGeoreference` object.

## Overrides

### `public override string ToString()`

Returns a simple text representation showing ID and most recent position.

## Static Factory

### `public static GameObject SpawnRID(JSONNode flight)`

Creates and initializes a new RID object.

Typical steps:

1. Create a new GameObject.
2. Add the `RID` component.
3. Ensure `cesiumGeoreference` is set (e.g. `GameObject.Find("CesiumGeoreference")`).
4. Call `RIDUpdate(flight)` to parse and place the RID.
5. Call `RIDVisualizer()` to start loading the drone model.
6. Set the GameObject name to `"RID <id>"`.
7. Return the object.

## Public Methods

### `public void RIDUpdate(JSONNode flight)`

Updates the RID from incoming JSON:

- Parses ID and `mostRecentPosition` from the JSON.
- Calls `WorldPlacementHandler()` to update the globe anchor’s location.

## Internal Behaviour (Typical)

Parsing:

- Extracts:
  - `id`
  - `lat`, `lng`, `alt` for `mostRecentPosition`.

Placement:

- `WorldPlacementHandler()` calls `PlaceRIDCesium()`:
  - Parents the object under `cesiumGeoreference`.
  - Adds a `CesiumGlobeAnchor`.
  - Sets `longitudeLatitudeHeight` using the most recent (lon, lat, alt).

Visualization:

- `RIDVisualizer()` starts a coroutine `LoadDroneModel()`:
  - Loads a prefab from `Resources/DroneModels/Drone` (or a configured name).
  - Instantiates it as a child at local origin.
  - Sets its layer (e.g. `"Drone"`).

An internal `FindDroneModel()` may exist but be unimplemented (throwing `NotImplementedException`).

## Usage Example

    JSONNode ridJson = flightNode; // from RID API
    GameObject ridGO = RID.SpawnRID(ridJson);

    // On subsequent updates:
    ridGO.GetComponent<RID>().RIDUpdate(updatedRidJson);