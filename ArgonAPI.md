## Description
Centralised class for calling Argon’s REST endpoints, used by VizUTM managers (`GeofenceManager`, `FlightDeclarationManager`, `RIDManager`).

## Overall request pattern
All three API calls (`GetAllGeofences`, `GetAllFlightDeclarations`, `GetRIDDataForGivenViewBoundingBox`) share the same structure:

1. **Public entry point:** Called by other scripts with `onSuccess`, `onError`, and optional `queryParameters`. Uses `CoroutineUtility.Instance.RunCoroutine(...)` to run a private coroutine from a static context. e.g. `GetAllGeofences` 

2. **Access-token gate:** Private coroutine first checks `AccessTokenManager.AccessToken`. If `null`, logs `"No valid access token received from Access Token Manager"` and `yield break;`.

3. **URL construction: **  
   - Base: `APIEnv.argonURL`  
   - Path: endpoint-specific segment  
   - Optional query string: `queryParameters` (often produced by `QueryParser`).

4. **UnityWebRequest GET**  
   - `UnityWebRequest.Get(url)`  
   - Headers:
     - `Content-Type: application/json`
     - `Authorization: "Bearer " + AccessTokenManager.AccessToken`

5. **Async send + callback**  
   - `yield return request.SendWebRequest();`  
   - On `UnityWebRequest.Result.Success`:
     - Logs `"Response: <body>"`.
     - Invokes `onSuccess?.Invoke(request.downloadHandler.text);`.
   - On error:
     - Logs `"Error: <request.error>"`.
     - Invokes `onError?.Invoke(request.error);` (if non-null).

This pattern gives you a single, consistent way to add more Argon endpoints: create a public wrapper + private coroutine pair following the same steps.

---

## Public API

### `public static void GetAllGeofences(Action<string> onSuccess, Action<string> onError = null, string queryParameters = "")`

Fetches **all geofences** from Argon.

- **URL:**  
  `APIEnv.argonURL + "/geo_fence_ops/geo_fence" + queryParameters`
- **Parameters:**
  - `onSuccess` – called with the raw JSON response body when the request succeeds.
  - `onError` – called with `request.error` when the request fails (optional).
  - `queryParameters` – URL query string (typically built with `QueryParser`), e.g. `"?view=xyz&start_date=2025-01-01"`.

Internally starts `GetAllGeofencesCoroutine`.

---

### `public static void GetAllFlightDeclarations(Action<string> onSuccess, Action<string> onError = null, string queryParameters = "")`

Fetches **all flight declarations** from Argon.

- **URL:**  
  `APIEnv.argonURL + "/flight_declaration_ops/flight_declaration" + queryParameters`
- **Parameters:**
  - `onSuccess` – called with the raw JSON response body on success.
  - `onError` – called with `request.error` on failure (optional).
  - `queryParameters` – optional query string (from `QueryParser` or custom).

Internally starts `GetAllFlightDeclarationsCoroutine`.

---

### `public static void GetRIDDataForGivenViewBoundingBox(Action<string> onSuccess, Action<string> onError = null, string queryParameters = "")`

Fetches **Remote ID (RID) display data** for the current view / bounding box.

- **URL:**  
  `APIEnv.argonURL + "/rid/display_data" + queryParameters`
- **Parameters:**
  - `onSuccess` – called with the raw JSON response body on success.
  - `onError` – called with `request.error` on failure (optional).
  - `queryParameters` – typically encodes the view bounding box or other filters.

Internally starts `GetRIDDataForGivenViewBoundingBoxCoroutine`.

---

### `public static string QueryParser(string view = "", DateTime? startDate = null, DateTime? endDate = null)`

Helper function to build a query string for the GET endpoints.

- **Parameters:**
  - `view` – optional view identifier (e.g. map view / bounding box name).
  - `startDate` – optional start date filter; formatted as `"yyyy-MM-dd"`.
  - `endDate` – optional end date filter; formatted as `"yyyy-MM-dd"`.

- **Behaviour:**
  - Internally uses a `StringBuilder` and a local helper `AddParam(string key, string value)`.
  - Each parameter is URL-escaped using `Uri.EscapeDataString`.
  - Parameters are joined with `&`.
  - Returns:
    - `""` (empty string) if there are no parameters.
    - Otherwise `"?" + <paramString>`.

- **Example:**

```C#
  var query = ArgonAPI.QueryParser(
      view: "current_view",
      startDate: DateTime.UtcNow.AddDays(-1),
      endDate: DateTime.UtcNow);

  ArgonAPI.GetAllGeofences(
      onSuccess: json => { /* parse & update */ },
      onError: Debug.LogError,
      queryParameters: query);
```