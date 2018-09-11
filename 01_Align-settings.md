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

# 3. Branching Rules

I am trying to re-organize the branching rules, not by thinking alone from scratch but by introducing one of the best practices, which is [this](http://nvie.com/posts/a-successful-git-branching-model/) one made by Mr. Vincent Driessen back in 2010. there is an extension of git called "git-flow extension" implementing his concept, but my intension is not to introduce the extension but only the concepts, since the scale of our development is rather small (only five of us). 

I won't (be able to) repeat the contents here, but the key points are below:  
> * 2 "main branches" which are called "master" and "develop"  
> * 3 types of "supporting branches" called "Feature branches", "Release branches" and "Hotfix branches"  

In our case, "master" branch will be used when we finished developing of Ver. 0.5. Before that moment it stays as the record of Tokyo WS. "develop" was created, deriving from "master". "develop" will always be the main trunk of our development.  

We will use a lot of "Feature" branches when we need to develop/modify some part of the codes. we make for example "feature-change-class-properties" branch or "feature-change-component-X" branch. The lifetime of a "Feature" branch is just until the finish of that specific purpose. Once the develop/modify finishes, the "Feature" branch will be merged back to "develop" branch (please don't merge back to "master" ! ). Once it is merged to the "develop", the Feature branch should be deleted both from local and remote.

Since we will need to track the past changes in the future, please be specific to the kind of change purposed by each "Feature" branch. We might feel like changing / improving some parts which occasionally occur to the mind while working with tasks purposed by the "Feature", but please don't do that. Instead you could write down in the To-Do lists in "Project" in GitHub.

And since "develop" will merge other branches by somebody else's "Feature" branches while you work with your "Feature" branch, it should be desirable that you work with your Feature branch in a short time frame, or from time to time you pull the current "develop" to your feature so that there will be less conflict items when you merge back your Feature branch to "develop".

(update 9th Mar. below)

The naming rules of Feature/Release/Hotfix branches: (for the moment, only Feature matters..)

For those "Supporting Branches", the name of the branch should start with "Feature_" (or "Release_", "Hotfix_"), followed by the content of the change, such as "Feature_Change-X-Class", etc.