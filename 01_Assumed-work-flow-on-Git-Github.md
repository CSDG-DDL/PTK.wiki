# When you start modifying  
1. Always make sure you have the **latest "develop" branch** in your **local**.  
`git pull origin develop`    
  
2. Make a dedicated **Feature branch** in your **local** according to the nature of your development.  
`git checkout -b Feature_XX` 
   
3. "code code code" 
  
4. Add files to the "staging area" for a commit.  
`git add *` (typing * means you'll add all the modified and newly created files to the staging area.)  
or in case you want to add files selectively:  
`git add (filepath)` you'll know the filepath by typing `git status`  
  
5. Commit the change in your Feature_XX branch in your local.  
`git commit -m 'comments for the commit' `  
this commenting is important for further references.  
  
6. Switch to your local "develop" branch  
`git checkout develop`  
7. Once again do the procedure #1 so you can make sure there's no update on remote "develop".  
`git pull origin develop`  
8. Merge the change in your working branch (Feature_XX) to your local develop.  
`git merge Feature_XX`  
9. If there's no problem, push your local "develop" branch to the remote "develop".  
`git push origin develop`  