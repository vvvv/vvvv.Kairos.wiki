# Kairos Deployment 

Kairos follows a modular approche. It is composed of the following modules:
* [VL.AlchemX](../tree/main/VL.AlchemX)
* [VL.LayerX](../tree/main/VL.LayerX)
* [VL.Kairos.Runtime](../tree/main/VL.Kairos.Runtime) 
* [VL.Kairos](../tree/main/VL.Kairos)
* [VL.Touchy](../tree/main/VL.Touchy) 

Every module lives in a separte folder in this repository. Every module is published as separate nuget. The depedendecis a shown in this graph.

## Step by Step deploymnet guide
The step by step guide shows the complete publishing process. Id there are changes just in one module, just this and it dependencies could be updated. 

### Step 1: Deploy VL.AlchemX
* Check actual version of [VL.AlchemX on nuget.org](https://www.nuget.org/packages/VL.AlchemX)
* Go to the repository actions an select the workflow 'release-alchemx' and press Runw-orkflow
![image](https://github.com/KairosResearchLab/Kairos/assets/358332/2f9eb3e7-49b4-49a3-960c-7e0e53313bba)
* Select the branch to deploy. Normally the main branch.   
![image](https://github.com/KairosResearchLab/Kairos/assets/358332/785d4694-3073-472d-9b67-ff197b5aebfd)
* Increase the version number after the semver specification. More information about this can be find in the [developer section](../wiki/Developer-manual#versioning-scheme)

### Step 2: Deploy VL.LayerX
* Update the VL.AlchemX dependency in the nuget specification file [VL.LayerX.nuspec](../blob/main/VL.LayerX/deployment/deployment/VL.LayerX.nuspec#L16).  
* Check actual version of [VL.LayerX on nuget.org](https://www.nuget.org/packages/VL.LayerX)



 
