# FlightDeclarationManager

## Description

`FlightDeclarationManager` is a `MonoBehaviour` that:

- Fetches flight declaration data from Argon via `ArgonAPI`.
- Spawns and updates `FlightDeclaration` GameObjects.
- Removes declarations that disappear from the backend.
- Supports spawning from sample JSON for offline/demo use.

It follows the same pattern as `GeofenceManager`.

## Fields

- `public string sampleJSON;`  
  Embedded sample flight declaration dataset.

- `private Coroutine loopCoroutine;`  
  Reference to the polling coroutine.

- `public List<GameObject> flightDeclarationList = new List<GameObject>();`  
  Legacy list for the “spawn-only” code path.

- `public Dictionary<Guid, GameObject> flightDeclarationSpawnedList = new Dictionary<Guid, GameObject>();`  
  Mapping from declaration ID to GameObject.

- `public bool test;`  
  Inspector flag used for experimentation / debugging.

## Unity Messages

### `private void OnEnable()`

- Subscribes `StartUpdateLoop` to `AccessTokenManager.AccessTokenObtained`.

### `private void OnDisable()`

- Unsubscribes and stops the update loop (if running).

## Public Methods

### `public void SpawnCachedData()`

- Uses `sampleJSON` to populate the scene by calling the incremental update method.

### `public void StartUpdateLoop()`

- Starts `FlightDeclarationUpdateLoop()` if not already running.

### `public void StopUpdateLoop()`

- Stops the update loop and clears `loopCoroutine`.

## Private Methods

### `void LoadAllFlightDeclarations()`

Legacy one-shot fetch:

- Calls `ArgonAPI.GetAllFlightDeclarations`.
- Forwards the response to `UpdateAllFlightDeclarationsLegacy`.

### `void UpdateAllFlightDeclarationsLegacy(string response)`

Legacy behaviour:

- Parses JSON and spawns declarations for all results via `FlightDeclaration.SpawnFlightDeclaration`.
- Stores them in `flightDeclarationList`.
- Does not handle updates/removals.

### `void UpdateAllFlightDeclarations(string response)`

Incremental sync:

1. Parse root JSON node.
2. Build a `HashSet<Guid>` containing IDs from the latest response.
3. For each declaration:
   - If ID already exists in `flightDeclarationSpawnedList`:
     - Call `FlightDeclarationUpdate` on the existing component.
   - Else:
     - Spawn a new declaration and add to the dictionary.
4. For any ID present locally but absent from the latest set:
   - Destroy its GameObject and remove it from the dictionary.

### `private IEnumerator FlightDeclarationUpdateLoop()`

Polling loop:

- Repeatedly:
  - Call `ArgonAPI.GetAllFlightDeclarations` with a callback into `UpdateAllFlightDeclarations`.
  - Wait for the request to finish.
  - Wait a fixed delay (e.g. 5 seconds).
  - Repeat until `StopUpdateLoop()` is called.

## Usage
```C#
    public class FlightDeclarationsBootstrap : MonoBehaviour
    {
        [SerializeField] private FlightDeclarationManager manager;

        private void Start()
        {
            // Demo:
            // manager.SpawnCachedData();
            // Live mode starts automatically after token is obtained.
        }
    }
```