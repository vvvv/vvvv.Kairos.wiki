# Kairos Deployment 

Kairos follows a modular approche. It is composed of the following modules:
* [VL.AlchemX](../tree/main/VL.AlchemX)
* [VL.LayerX](../tree/main/VL.LayerX)
* [VL.Kairos.Runtime](../tree/main/VL.Kairos.Runtime) 
* [VL.Kairos](../tree/main/VL.Kairos)
* [VL.Touchy](../tree/main/VL.Touchy) 

Every module lives in a separte folder in this repository. Every module is published as separate nuget. The depedendecis a shown in this graph.

![Specifications - VL Kairos dependency graph](https://github.com/KairosResearchLab/Kairos/assets/358332/7c819185-7ae2-428e-a58c-11b3f4217c18)

## Step by Step deploymnet guide
The step by step guide shows the complete publishing process. Id there are changes just in one module, just this and it dependencies could be updated. 

### Step 1: Deploy VL.AlchemX
* Check actual version of [VL.AlchemX on nuget.org](https://www.nuget.org/packages/VL.AlchemX)
* Go to the repository actions an select the workflow 'release-alchemx' and press Run-workflow
![image](https://github.com/KairosResearchLab/Kairos/assets/358332/2f9eb3e7-49b4-49a3-960c-7e0e53313bba)
* Select the branch to deploy. Normally the main branch   
![image](https://github.com/KairosResearchLab/Kairos/assets/358332/785d4694-3073-472d-9b67-ff197b5aebfd)
* Increase the version number after the semver specification. More information about this can be find in the [developer section](../wiki/Developer-manual#versioning-scheme)
* Add a desciption
* Run workflow

### Step 2: Deploy VL.LayerX
* Wait for the updated VL.AlchemX version
* Update the VL.AlchemX dependency in the nuget specification file [VL.LayerX.nuspec](../blob/main/VL.LayerX/deployment/VL.LayerX.nuspec#L16)
* Check actual version of [VL.LayerX on nuget.org](https://www.nuget.org/packages/VL.LayerX)
* Go to the repository actions an select the workflow 'release-alchemx' and press Run-workflow  
![image](https://github.com/KairosResearchLab/Kairos/assets/358332/d1240c30-9dbb-482d-9f5f-370b247040e9)
* Select the branch to deploy. Normally the main branch.  
* Increase the version number after the semver specification. More information about this can be find in the [developer section](../wiki/Developer-manual#versioning-scheme)
* Add a desciption
* Run workflow

### Step 3: Deploy VL.Kairos.Runtime
* Wait for the updated VL.LayerX version
* Update the VL.LayerX dependency in the nuget specification file [VL.Kairos.Runtime.nuspec](../blob/main/VL.Kairos.Runtime/deployment/VL.Kairos.Runtime.nuspec#L16) 
* Check actual version of [VL.Kairos.Runtime on nuget.org](https://www.nuget.org/packages/VL.Kairos.Runtime)
* Go to the repository actions an select the workflow 'release-kairos-runtime' and press Run workflow  
![image](https://github.com/KairosResearchLab/Kairos/assets/358332/c5b16715-70ca-4177-87a5-b2c0a810095c)  
* Increase the version number after the semver specification. More information about this can be find in the [developer section](../wiki/Developer-manual#versioning-scheme)  
* Add a desciption
* Run workflow

### Step 4: Deploy VL.Touchy
* Check actual version of [VL.Touchy on nuget.org](https://www.nuget.org/packages/VL.Touchy)
* Go to the repository actions an select the workflow 'release-touchy' and press Run-workflow
![image](https://github.com/KairosResearchLab/Kairos/assets/358332/36a4460c-17fb-4419-bf73-b4acc3ecfef8)
* Select the branch to deploy. Normally the main branch.   
* Increase the version number after the semver specification. More information about this can be find in the [developer section](../wiki/Developer-manual#versioning-scheme)  
* Add a desciption
* Run workflow

### Step 5: Deploy VL.Kairos
* Wait for the updated VL.Touchy version
* Wait for the updated VL.Runtime version
* Update the VL.Kairos.Runtime and VL.Touchy dependency in the nuget specification file [VL.Kairos.Runtime.nuspec](../blob/main/VL.Kairos/deployment/VL.Kairos.nuspec#L16)  
* Check actual version of [VL.Kairos.Runtime on nuget.org](https://www.nuget.org/packages/VL.Kairos.Runtime)
* Go to the repository actions an select the workflow 'release-kairos' and press Run workflow  
![image](https://github.com/KairosResearchLab/Kairos/assets/358332/a6b2c7d9-2ffa-46a8-b5b6-c05f4e869d71)
* Increase the version number after the semver specification. More information about this can be find in the [developer section](../wiki/Developer-manual#versioning-scheme)
* Add a desciption
* Run workflow

### Step 6: Download an test the deployment
* Wait for the updated VL.Kairos version
* Open latest vvvv gamma preview and test VL.Kairos
* Open some helppatches and check for error in the debug window



 
