## Description

`ArgonAPI` is a static helper that wraps HTTP calls to Argon endpoints:

- Fetching geofences.
- Fetching flight declarations.
- Fetching RID display data.
- Building query strings for date and view filters.

It uses `AccessTokenManager.AccessToken` for bearer authentication and `CoroutineUtility` to run coroutines.

## Geofence API

### `public static void GetAllGeofences(Action<string> onSuccess, Action<string> onError = null, string queryParameters = "")`

Fetches geofences from Argon.

- **URL**  
  `APIEnv.argonURL + "/geo_fence_ops/geo_fence" + queryParameters`

- **Headers**  
  `Content-Type: application/json`  
  `Authorization: Bearer <AccessTokenManager.AccessToken>`

- **Parameters**
  - `onSuccess` – called with raw JSON response on success.
  - `onError` – called with error message on failure (optional).
  - `queryParameters` – query string starting with `?` (can be built with `QueryParser`).

If there is no valid access token, logs a message and returns.

## Flight Declaration API

### `public static void GetAllFlightDeclarations(Action<string> onSuccess, Action<string> onError = null, string queryParameters = "")`

Fetches flight declarations.

- **URL**  
  `APIEnv.argonURL + "/flight_declaration_ops/flight_declaration" + queryParameters`

Parameters and behaviour mirror `GetAllGeofences`.

## RID API

### `public static void GetRIDDataForGivenViewBoundingBox(Action<string> onSuccess, Action<string> onError = null, string queryParameters = "")`

Fetches RID display data for the current view bounding box.

- **URL**  
  `APIEnv.argonURL + "/rid/display_data" + queryParameters`

Parameters and behaviour mirror the other methods.

## Query Helper

### `public static string QueryParser(string view = "", DateTime? startDate = null, DateTime? endDate = null)`

Builds a query string for the above calls.

- Adds `view=<view>` if provided.
- Adds `start_date=yyyy-MM-dd` and/or `end_date=yyyy-MM-dd` if provided.
- Returns either:
  - `""` – if no parameters were provided, or
  - `"?" + ...` – with `&`-joined parameters.

## Usage Example
```
    var query = ArgonAPI.QueryParser(
        view: "current_view",
        startDate: DateTime.UtcNow.AddDays(-1),
        endDate: DateTime.UtcNow);

    ArgonAPI.GetAllGeofences(
        onSuccess: json =>
        {
            // process geofences
        },
        onError: err =>
        {
            Debug.LogError(err);
        },
        queryParameters: query);
```