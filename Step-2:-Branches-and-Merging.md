So far we've just been working on the "main" branch, which we cloned and have been pushing to from our remote (AKA origin) repository. However, in group projects this can cause issues if many users are simultaneously working on the same code. If someone pushes before another user has "pulled" their changes, and that user tries to run a `git push`, git will first complain and ask you to perform a pull. If the changes are fully compatible, a simple git push may be sufficient. However, if they are not, a merge step will be required [more detailed info here](https://git-scm.com/docs/git-merge). An example of this process is shown below. 

	  A---B---C origin
	 /         \
    D---E---F---G---H main 


In practice we may not want to directly push changes directly to the main "branch" of the repo, since we want to make sure that the main branch is fully functional. To do this, we'll switch to a separate branch, that we'll call "dev" (for development), using ```git checkout -b dev```. We'll then use all of the same steps as before, but instead we would push changes to "dev" using the command ```git push origin dev```. This new branch structure looks like this

          A dev
	 /         
    D---E main 

When we're ready, we can then merge these changes with the main branch on github using a Pull Request. To perform a pull request, we can just go to the [repo on github](https://github.com/joshuailevy/NICD-tutorials/), click on pull request, and select the desired branch to merge into main. 

