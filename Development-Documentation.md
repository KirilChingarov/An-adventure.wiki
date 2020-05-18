# Platform :    
  
The project is built using Unity editor v.2019.3.3f1(64-bit) and C#.  
  
# Code Base:  
[Code Base](https://github.com/KirilChingarov/An-adventure/)  
  
# Tools and requirements :  

**Operating system**    
* Windows: Windows 7 (SP1+) and Windows 10, 64-bit versions only ;  
* macOS: Sierra 10.12.6+ ;  
* Linux: Ubuntu 16.04, Ubuntu 18.04, and CentOS 7 ;  
  
**IDE**    
Built-in Visual Studio.  
  
# **VCS and branching strategy:**  
Git is used as a version control system. The branching strategy is Git flow. The master branch contains the last stable version. The development branch branches from master, merges in it and contains the latest version. The feature branches branch off development and contain separate features. They are later merged in development. The bugfix branches branch off development or master and are merged back in development or master. The release branches contain the latest build of the game.  
  
# Setting up :  
1. Download and install the Unity hub: https://store.unity.com/download ;  
2. Open the hub and navigate to "Installs" ;  
3. Click "Add" and check the listed versions ;  
4. If v.2019.3.3f1 is not on the list go to https://unity3d.com/get-unity/download/archive and download it ;  
5. Locate the package from the hub and install it.  

# Building the project :  
1. Clone the repository :  
`git clone https://github.com/KirilChingarov/An-adventure.git`  
2. Checkout "development" branch :  
`git checkout development`  
3. Pull the latest changes :  
`git pull origin development`  
   
# Keybindings  
Horizontal Movement - A/D  
Jump/Double Jump - Space  
Dash - A/W/D + L. Shift  
Melee Attack - Left Mouse Button  
Fireball - Right Mouse Button
  
# Official documentation : 
https://docs.google.com/document/d/1jMp_YyhrrpSB13ug9ZhL5P3dHdX4IaO3TfYI4kwdHsk/edit  

# Other useful links:  
[Git Flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)  
[Unity Manual](https://docs.unity3d.com/Manual/index.html)  
[A*Pathfinding](https://arongranberg.com/astar/documentation/4_2_1_d6eff531/)  
[AiryUI](https://assetstore.unity.com/packages/tools/gui/airy-ui-easy-ui-animation-135898)  
[Low Poly Assets](https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153)  
[Mini Legion Grunt](https://assetstore.unity.com/packages/3d/characters/humanoids/mini-legion-grunt-pbr-hp-polyart-98187)