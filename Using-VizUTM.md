# Introduction
VizUTM can be set up and developed without a live UTM backend. If this is the case, there is no need to configure the environment variables. 

# Creating the Project
Create a new Universal 3D (URP) project (Unity 2022) from Unity Hub. 
You need to then configure the layers in the project. Find the layers drop-down in the top right corner of the editor and choose `Edit layers...`. Add the following layers:
- User Layer 10: Drone
- User Layer 11: Geofence
- User Layer 12: FlightDeclaration

# Configuring the Scene
VizUTM was designed with a general 5-step workflow in mind (see [[Architecture]] and [[Implementation]] for more info.):
1. Obtain the data from Argon
2. Parse the data from Argon into a usable format
3. Convert the geodetic representation into the Cartesian system
4. Generate the 3D model
5. Place the generated model into the scene

To set up VizUTM to run in a scene, we need to replicate this flow using the component scripts.

In the Unity scene, create a new Game Object in the scene hierarchy and name it `GameManager`. Add the following scripts to `GameManager`:
- [[AccessTokenManager]]
- [[GeofenceManager]]
- [[FlightDeclarationManager]]
- [[RIDManager]]

This covers steps 1-4 in the general workflow. To complete step 5, we must add a `CesiumGeoreference` object to the scene:
1. Open the Cesium window (next to the scene hierarchy tab). If the window is not present, then from the Editor Toolbar, choose `Cesium->Cesium`.
2. Under Quick Add Cesium ion Assets, add Google Photorealistic 3D Tiles with the plus icon next to it.
3. Under Quick Add Basic Assets, add Dynamic Camera. 
4. Delete `MainCamera` from the scene hierarchy (if present) to avoid conflicts with the dynamic camera. 

This will add a Cesium Georeference object to the scene with a child object for the Google Photorealistic 3D tiles. You can set the location being displayed by selecting `CesiumGeoreference` and then adjusting the Origin to your Lat, Long, and Height from the Inspector. 

With the scene configured, there are two ways to proceed with running the scene:
1. [Live Mode](#live-mode)
2. [Cache Mode](#cache-mode)

# Live Mode
This section covers the setup to run the scene with live data. 

## Configuring the Environment Variables
The environment variables for the API calls are stored in [[APIEnv]]. To make API calls to a live backend, the following variables must be set:
- passportURL: The URL for the Passport server handling authentication.  
- argonURL: The URL for the Argon server. 
- clientIdCC: The ID token for your client from the Client Credentials (CC) flow.
- clientSecretCC: The secret token for your client from the CC flow. 

[[AccessTokenManager]] currently supports only the CC flow. 

## Testing the Scene
With the scene configured and the environment variables set, you can run the scene. 

# Cache Mode
This section covers the setup to run the scene with sample data. 
## Calling the Sample
Create a new script `GameManager` and copy and paste the code into it. 
```C#
using UnityEngine;

public class GameManager : MonoBehaviour
{
    public GeofenceManager GeofenceManager;
    public FlightDeclarationManager FlightDeclarationManager;

    void OnEnable()
    {
        // Auto-assign if not set in Inspector
        if (GeofenceManager == null)
        {
            GeofenceManager = FindObjectOfType<GeofenceManager>();
        }

        if (FlightDeclarationManager == null)
        {
            FlightDeclarationManager = FindObjectOfType<FlightDeclarationManager>();
        }

        // Call SpawnCachedData() on each, if found
        if (GeofenceManager != null)
        {
            GeofenceManager.SpawnCachedData();
        }
        else
        {
            Debug.LogWarning("No GeofenceManager found in the scene.");
        }

        if (FlightDeclarationManager != null)
        {
            FlightDeclarationManager.SpawnCachedData();
        }
        else
        {
            Debug.LogWarning("No FlightDeclarationManager found in the scene.");
        }
    }
}
```

Add this script as a component to the `GameManager` Game Object in the scene. Disable the `AccessTokenManager` component in the `GameManager` Game Object. 

## Setting the Location
To set the location for VizUTM's built-in DT sample, set the coordinates as follows:
- **Latitude:** 41.8875
- **Longitude:** -87.63398
- **Height:** 700

## Testing the Scene
Run the scene in play mode, and the digital twins will be displayed through the city. 