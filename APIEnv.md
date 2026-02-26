# APIEnv

## Description

`APIEnv` is a static configuration holder for all Argon-related endpoints and credentials used by `AccessTokenManager` and `ArgonAPI`.

> [!warning] 
> All of these fields are compiled into the build. Do not ship real secrets in a production build. Use a secure configuration mechanism for production.

## Static Properties
### URLs
- `passportURL`: Base URL of the Argon “Passport” OAuth server.
  - Example: `https://passport.example.com`
- `argonURL`: Base URL of the Argon core API.
  - Example: `https://argon.example.com`

### Client Credentials
- `clientIdPKCE`
- `clientSecretPKCE`
- `clientIdCC`
- `clientSecretCC`
- `clientIdRO`
- `clientSecretRO`

These correspond to Argon OAuth client IDs and secrets for different flows:
- **PKCE** – typically interactive user login on public clients.
- **Client Credentials (CC)** – machine-to-machine access, used by `AccessTokenManager` in the current implementation.
- **Resource Owner (RO)** – password-based flow, if needed.

### User Credentials
Hard-coded username/password for an Argon user account. These are currently unused.
- `username`
- `password`

### Scope
- `scope`: Default OAuth scope requested by [[AccessTokenManager]]. 
  - Currently set to `"argonserver.read argonserver.write"`. 

### API Endpoints
Currently unimplemented, but endpoints could be declared here to avoid hardcoding URLs for the API calls in [[ArgonAPI]].

## Usage
```csharp
// Configure endpoints and credentials (e.g., in an editor script or initialization code)
APIEnv.passportURL = "https://passport.dev-argon.example.com";
APIEnv.argonURL = "https://argon.dev-utm.example.com";

APIEnv.clientIdCC = "<client-id>";
APIEnv.clientSecretCC = "<client-secret>";
```