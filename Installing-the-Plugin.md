# Prerequisites
VizUTM depends on the following Unity packages:
- Splines
- Cesium for Unity

Unity packages can automatically install dependencies when specified, but only if they are available in the project registry. Cesium for Unity is not available in the Unity Package Registry, so it must be added manually to the project registry before VizUTM can be installed. 

To add Cesium to the project registry, in the Unity project:
1. Go to `Edit->Project Settings` from the toolbar at the top. 
2. Navigate to the Package Manager menu from the list on the left of the project settings window. 
3. Add a new Scoped Registry with the following settings and click Save:
	- **Name:** Cesium
	- **URL:** https://unity.pkg.cesium.com
	- **Scope(s):** com.cesium.unity

A more detailed tutorial for setting up Cesium for Unity is provided [here](https://cesium.com/learn/unity/unity-quickstart/).

# Installing VizUTM
## Installing from Download
There are two ways to download and install this plugin. Specific plugin versions can be downloaded as `zip` or `tar.gz` from the releases section. Alternatively, you can clone or download the repository as a `zip` file to obtain the latest commits. `zip` files need to be extracted before they can be installed. 

To install the package:
1. Open the package manager from `Window->Package Manager` from the toolbar in the Editor. 
2. Select the option to add a new plugin (plus icon, top left corner of the package manager window) 
3. For `.tar.gz`, choose **Add package from tarball...** and select the `.tar.gz` file from disk.  
   _OR_  
   Choose **Add package from disk...** and select the `package.json` file from the extracted `zip` or cloned project folder.


## Installing from Git
Installing the package directly from Git lets you install the plugin with all the latest commits. To proceed:
1. Open the package manager from `Window->Package Manager` from the toolbar in the Editor. 
2. Select the option to add a new plugin (plus icon, top left corner of the package manager window) and choose `Add package from git URL...`. 
3. In the field for URL, copy the following link and choose `Add`: https://github.com/KU-USL/VizUTM.git

From testing, Unity requires `.git` in the URL to correctly identify the project for download.

# Version conflicts
Unity prefers to go for the latest versions of the packages when installing them automatically. However, there are known issues when using VizUTM with the latest versions of its dependencies. For compatibility, ensure the following versions are used:
- Splines: 2.6.1 
- Cesium for Unity: 1.16.2

## Changing the Version of Cesium
Cesium can be downgraded within the Unity project from the package manager. Find the package and then under `Version History`, choose `See other versions`. Find version 1.16.2 and then choose `Update`.

## Changing the Version of Splines
With the editor closed, open the project folder and then `Packages->manifest.json`. Add the following line to the start of the dependencies list:
```
 "com.unity.splines": "2.6.1", 
```