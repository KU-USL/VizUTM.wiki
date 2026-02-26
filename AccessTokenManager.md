# AccessTokenManager

## Description

`AccessTokenManager` is a `MonoBehaviour` that:

- Obtains OAuth access tokens from Argon Passport using the **Client Credentials** flow.
- Keeps the token refreshed before expiry.
- Raises an event when the first valid token is obtained so other managers can start their update loops.

Attach this script to a central GameObject (e.g. `GameManager`) that exists for the lifetime of the app.

## Events

- `public static event Action AccessTokenObtained;`  
  Invoked once when the first access token is successfully retrieved.  
  Managers such as `GeofenceManager` and `FlightDeclarationManager` subscribe to this to start their polling loops.

## Properties

- `public static string AccessToken { get; }`  
  Returns the current access token if still valid. Returns `null` when expired, prompting callers to wait for a refresh.

## Fields

- `private bool firstAccessToken = true;`  
  Tracks whether this is the first successfully obtained token to gate the event.

- `private static string accessToken;`  
  Backing storage for the current access token.

- `private static string refreshToken;`  
  Reserved for a refresh-token flow (not actively used).

- `private static DateTime tokenExpiryDate;`  
  UTC time at which the token is considered expired.

- `private int bufferTime = 60;`  
  Seconds subtracted from the server’s `expires_in` value to refresh early.

## Unity Messages

### `void Start()`

- Called by Unity when the component is enabled.
- Starts the token management coroutine:

    StartCoroutine(AccessTokenLoopCCFlow());

## Coroutines

### `IEnumerator AccessTokenLoopCCFlow()`

Implements the **Client Credentials** token loop:

1. Builds the token URL:

       var url = APIEnv.passportURL + "/o/token/";

2. Creates a `WWWForm` with:

       form.AddField("grant_type", "client_credentials");
       form.AddField("client_id", APIEnv.clientIdCC);
       form.AddField("client_secret", APIEnv.clientSecretCC);
       form.AddField("scope", "argonserver.write argonserver.read");
       form.AddField("audience", APIEnv.argonURL);

3. Sends a POST request with `UnityWebRequest.Post`.
4. On success:
   - Parses `access_token` and `expires_in` from the JSON response.
   - Sets `accessToken` and computes `tokenExpiryDate`.
   - If `firstAccessToken`:
     - Invokes `AccessTokenObtained`.
     - Sets `firstAccessToken = false`.
   - Waits `(expires_in - bufferTime)` seconds, then repeats.
5. On error:
   - Logs the error.
   - Immediately retries on next loop iteration.

## Usage Example
```
    private void OnEnable()
    {
        AccessTokenManager.AccessTokenObtained += OnTokenReady;
    }

    private void OnDisable()
    {
        AccessTokenManager.AccessTokenObtained -= OnTokenReady;
    }

    private void OnTokenReady()
    {
        // Start managers that require a valid token
        GetComponent<GeofenceManager>()?.StartUpdateLoop();
    }
```