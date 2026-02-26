# RIDManager

## Description

`RIDManager` is the Remote ID counterpart to `GeofenceManager` and `FlightDeclarationManager`:

- Fetches RID display data from Argon via `ArgonAPI.GetRIDDataForGivenViewBoundingBox`.
- Spawns and updates `RID` GameObjects.
- Keeps the current set of RIDs in sync with the backend using a polling loop.
- May support offline/demo mode via a local `sampleJSON` dataset.

> Note  
> Exact field and method names should be adjusted to match your actual `RIDManager.cs` implementation. This page follows the same pattern as the other managers.

## Typical Fields

- `public string sampleJSON;`  
  Sample RID data for offline use.

- `private Coroutine loopCoroutine;`  
  Reference to the polling coroutine.

- `public Dictionary<string, GameObject> ridSpawnedList;`  
  Mapping from RID ID to spawned `RID` GameObject.

## Unity Messages

- `private void OnEnable()`  
  Subscribes `StartUpdateLoop` to `AccessTokenManager.AccessTokenObtained`.

- `private void OnDisable()`  
  Unsubscribes and stops the update loop.

## Public Methods

- `public void SpawnCachedData()`  
  Uses `sampleJSON` to spawn RIDs via the same code path as live updates.

- `public void StartUpdateLoop()`  
  Starts the RID update loop when a token is available.

- `public void StopUpdateLoop()`  
  Stops the RID update loop.

## Private Methods (Pattern)

- `void LoadAllRIDs()`  
  Calls `ArgonAPI.GetRIDDataForGivenViewBoundingBox`, passing a callback into the main update method.

- `void UpdateAllRIDs(string response)`  

  Expected behaviour:

  1. Parse the JSON response.
  2. Build a set of latest RID IDs.
  3. For each RID in the response:
     - If ID exists in `ridSpawnedList`, call `RIDUpdate` on the existing component.
     - Otherwise, spawn a new `RID` via `RID.SpawnRID` and add it to the dictionary.
  4. For any ID present locally but not in the latest response:
     - Destroy its GameObject and remove it from the dictionary.

- `IEnumerator RIDUpdateLoop()`  

  Periodically:

  1. Build appropriate `queryParameters` (view bounds, time filters).
  2. Call `ArgonAPI.GetRIDDataForGivenViewBoundingBox`.
  3. Wait for the request to finish.
  4. Wait a fixed interval (e.g. 5 seconds).
  5. Repeat.

## Usage

- Attach `RIDManager` to the same `GameManager` that has `AccessTokenManager`.
- Configure it similarly to the other managers.
- Once the access token is obtained, the RID update loop runs automatically and spawns/upgrades/removes `RID` instances in the scene.