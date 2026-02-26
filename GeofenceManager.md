# GeofenceManager

## Description

`GeofenceManager` is a `MonoBehaviour` responsible for:

- Fetching geofence data from Argon via `ArgonAPI`.
- Spawning `Geofence` objects.
- Updating and removing them as the backend data changes.
- Providing a sample dataset for offline/demo use.

It typically lives on a `GameManager` object alongside `AccessTokenManager`.

## Fields

- `public string sampleJSON;`  
  Embedded sample geofence data, used by `SpawnCachedData()`.

- `private Coroutine loopCoroutine;`  
  Handle for the running update loop coroutine.

- `public List<GameObject> geofenceList = new List<GameObject>();`  
  Legacy list of geofence instances.

- `public Dictionary<Guid, GameObject> geofenceSpawnedList = new Dictionary<Guid, GameObject>();`  
  Maps geofence IDs to spawned GameObjects for incremental updates/removals.

## Unity Messages

### `private void OnEnable()`

- Subscribes `StartUpdateLoop` to `AccessTokenManager.AccessTokenObtained`.

### `private void OnDisable()`

- Unsubscribes from the event and stops the update loop if necessary.

## Public Methods

### `public void SpawnCachedData()`

- Uses the local `sampleJSON` string to populate the scene:
  - Parses the sample JSON.
  - Calls the update path to spawn geofences without contacting the backend.

### `public void StartUpdateLoop()`

- Starts the geofence polling loop if not already running.
- You typically don’t call this manually; it is triggered when the access token is obtained.

### `public void StopUpdateLoop()`

- Stops the running update loop and clears `loopCoroutine`.

## Private Methods

### `void LoadAllGeofences()`

Legacy one-shot fetch:

- Calls `ArgonAPI.GetAllGeofences`.
- On success, forwards to the legacy update method.

### `void UpdateAllGeofencesLegacy(string response)`

Legacy behaviour:

- Parses JSON and spawns geofences for all results, storing them in `geofenceList`.
- Does not handle updates/removal of existing geofences.

### `void UpdateAllGeofences(string response)`

Incremental behaviour (recommended path):

1. Parse the response into a root JSON node.
2. Build a `HashSet<Guid>` containing IDs from the latest results.
3. For each geofence in the response:
   - If its ID exists in `geofenceSpawnedList`:
     - Retrieve existing GameObject and call `GeofenceUpdate`.
   - Else:
     - Spawn a new geofence via `Geofence.SpawnGeofence` and add it to the dictionary.
4. For any IDs in `geofenceSpawnedList` that are not in the latest ID set:
   - Destroy the corresponding GameObjects and remove them from the dictionary.

### `private IEnumerator GeofenceUpdateLoop()`

Main polling loop:

- While running:
  - Call `ArgonAPI.GetAllGeofences` with a callback that calls `UpdateAllGeofences`.
  - Wait for the request to complete.
  - Wait a fixed interval (e.g. 5 seconds).
  - Repeat.

## Usage

Attach `GeofenceManager` to your `GameManager` and configure:

    // For live mode, do nothing: it will start once the token is ready.
    // For offline demo:
    geofenceManager.SpawnCachedData();