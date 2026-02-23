# Prerequisites
VizUTM depends on the following packages:
- Splines
- Cesium for Unity

# Installing VizUTM

# Version conflicts
There are known issues when using VizUTM with the latest versions of its requisite packages. For compatibility, ensure the following versions are used:
- Splines: Ver 2.6.1 
- Cesium for Unity: Ver 1.16.2

## Changing the Version of Cesium

## Changing the Version of Splines
 
Create a new Unity project and first import the Cesium for Unity package (instructions can be found [here](https://cesium.com/learn/unity/unity-quickstart/)). Download and extract the zip or tar file from releases. Then, go to the package manager and choose "Add a package from disk".

This package depends on the packages Splines and Cesium for Unity. While it will automatically install splines, Cesium is not available in Unity's registries. Thus, it needs to be installed first as Unity cannot find it on its own. Additionally, rendering issues have been observed with newer Splines package versions. Change the Splines package version to 2.6.1 if so.

Make sure it's Cesium 1.16.2. Cesium 1.22 gives a namespace not found error. It's likely that a namespace was changed. 