# Prerequisites

VizUTM depends on the following Unity packages:

- **Splines**
- **Cesium for Unity**

Unity packages can automatically install dependencies when specified, but only if those dependencies are available in the project’s package registry. Cesium for Unity is not available in the Unity Package Registry, so it must be added manually to the project registry before VizUTM can be installed.

To add Cesium to the project registry in your Unity project:

1. From the top menu bar, go to `Edit -> Project Settings`.
2. In the Project Settings window, select **Package Manager** from the list on the left.
3. Under **Scoped Registries**, add a new scoped registry with the following settings, then click **Save**:
   - **Name:** Cesium  
   - **URL:** `https://unity.pkg.cesium.com`  
   - **Scope(s):** `com.cesium.unity`

A more detailed tutorial for setting up Cesium for Unity is available [here](https://cesium.com/learn/unity/unity-quickstart/).

---

# Installing VizUTM

## Installing from Download

There are two ways to download and install this plugin:

- Download a specific plugin version as a `.zip` or `.tar.gz` file from the **Releases** section.  
- Clone the repository or download it as a `.zip` file to obtain the latest commits.

`.zip` files must be extracted before they can be installed.

To install the package:

1. Open the Package Manager from `Window -> Package Manager` in the Unity Editor.
2. Click the **+** (plus) icon in the top-left corner of the Package Manager window to add a new package.
3. Do one of the following:
   - For `.tar.gz`, choose **Add package from tarball...** and select the `.tar.gz` file from disk.  
     _OR_  
   - Choose **Add package from disk...** and select the `package.json` file from the extracted `.zip` or cloned project folder.

---

## Installing from Git

Installing the package directly from Git lets you install the plugin with the latest commits.

To proceed:

1. Open the Package Manager from `Window -> Package Manager` in the Unity Editor.
2. Click the **+** (plus) icon in the top-left corner of the Package Manager window and choose **Add package from git URL...**.
3. In the URL field, enter the following and click **Add**:  
   `https://github.com/KU-USL/VizUTM.git`

Based on testing, Unity requires the `.git` suffix in the URL to correctly identify the project for download.

---

# Version Conflicts

By default, Unity will automatically select the latest available versions of packages when installing them. However, there are known issues when using VizUTM with the latest versions of its dependencies. For compatibility, ensure the following versions are used:

- **Splines:** `2.6.1`  
- **Cesium for Unity:** `1.16.2`

---

## Changing the Version of Cesium

Cesium can be downgraded within the Unity project via the Package Manager:

1. Open `Window -> Package Manager`.
2. Find **Cesium for Unity** in the list of packages.
3. Under **Version History**, choose **See other versions**.
4. Locate version `1.16.2` and click **Update**.

---

## Changing the Version of Splines

To change the Splines version:

1. Close the Unity Editor.
2. In your project folder, open `Packages/manifest.json`.
3. Add the following line at the start of the `"dependencies"` list (or update the existing entry if it is already present):

   ```json
   "com.unity.splines": "2.6.1",