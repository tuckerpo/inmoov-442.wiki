`git tag -d <tagname>`

`git push origin :refs/tags/<tagname>`

`git tag <tagname> <commitId>`

`git push origin <tagname>`

Line 1 removes the tag in local env.

Line 2 removes the tag in remote env.

Line 3 adds the tag to different commit

Line 4 pushes the change to the remote

After you update the tag go edit your release on github by clicking releases->whatever release you are trying to edit-> and the edit button. The release might appear as a draft and say that the "Tag already exists." This is fine, just publish the release like before. Then, the release will be updated to whatever commit id you specified. 

Note* It is easy to get the commit id's mixed up. So, it doesn't hurt to double check.

This can be found on the following stackoverflow page: 
https://stackoverflow.com/questions/8044583/how-can-i-move-a-tag-on-a-git-branch-to-a-different-commit/21127037#21127037