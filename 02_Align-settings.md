# 1. Library folder

I relocated "Library" folder, and it is referenced in the relative way as follows:
If you create your working branch from the current "develop" branch, it should be already referenced.
(~~i.e. no manual change will be needed.~~ you don't have to re-link manually, when you prepare the library folder and files in it in advance. (updated on 13th Mar.2018))
  
(wherever in your local)  
├ Library/  
│ ├ GH_IO.dll  
│ ├ Grasshopper.dll  
│ ├ karamba.gha  
│ └ RhinoCommon.dll  
│  
├ PTK/ (or whatever folder name in your local)  
│ ├ PTK/  
│ ├ PTK.sln  
│ ├ README.md  
│ ├ .git (only visible when you show "Hidden Files" in the explorer)  
│ └ ...  
  
# 2. Changed "karamba.gha" & our "PTK.gha"'s location

### 2-1. Cause of the Karamba loading problem

It was revealed that the main cause of the error message related to karamba when launching grasshopper was that Grasshopper loads .gha by alphanumerical order (A.gha is always loaded before B.gha in the same folders). To ensure this, we need to place karamba.gha and "PTK.gha" in the same folder since grasshopper loads plugins from multiple folder locations and we don't know in which order they are loaded. Luckily our "(P)TK.gha" comes already after "(k)aramba.gha", we won't change the output name.

### 2-2. Where to put those files?

Having taken into the fact that the locations of Rhino & Grasshopper folder vary in the "absolute pass" (in my case they are "C:\Program Files\Rhinoceros 5.0 (64-bit)" and "D:\GH", respectively), I thought it a good option to use a Grasshopper's special folder called "components folder" where is designated also as a loading point for third-party plugins. please change the location of "karamba.gha" to your "components folder" manually.

### 2-3. How to copy automatically PTK.gha in the "components folder" when you "build"?

Post-build events are described in the "Properties" section of the Visual Studio project. I changed the description in there as follows:

Before:  
> Copy "$(TargetPath)" "$(TargetDir)$(ProjectName).gha"  
> Erase "$(TargetPath)"

meaning that it copies "..\PTK\bin\PTK.dll" file and rename it as "..\PTK\bin\PTK.gha", and it erases "..\PTK\bin\PTK.dll".
  
After:  
> Copy "$(TargetPath)" "%UserProfile%\AppData\Roaming\Grasshopper\Libraries\\$(ProjectName).gha"  
> Erase "$(TargetPath)"

meaning that it copies "..\PTK\bin\PTK.dll" file and rename it while move it to "..\AppData\Roaming\Grasshopper\Libraries\PTK.gha", and it erases "..\PTK\bin\PTK.dll". In this way of describing the location ("%UserProfile%"), it finds the right destination in each one's computer for generating file automatically.  

Just to make sure: You don't have to change manually this part, either, otherwise mentioned as "manually". The changes were already made with the latest remote "develop" branch. Above just tries to let you know what has been changed. 