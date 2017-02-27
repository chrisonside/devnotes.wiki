Git merge

So once you've pulled the latest changes into master, go back into your branch and: 

	git merge master
	
Git will merge lots of the files automatically for you. Where there are conflicts though, it will flag these up in git for you to resolve.

When you're looking in files with conflicts, the Head to ====== section is your code, the stuff below is the master version which you're merging in (this is the other way round to rebasing).

After you've resolved these conflicts in your text editor, run git status, then git add those files where you've resolved those conflicts (so that they are added to the impending merge commit). Then finally just commit all of the files - Git will have pre-populated the merge commit message for you.

###If you're working on a project with lots of people

It might well be best to git merge over git rebase, or else it could take ages to get your work checked in as you might take ages adding each of your commits when rebasing master, and you'll have to repeat this over and over if master keeps getting updated with other people's work. Whereas git merge will merge your work in much quicker (in one go I think, rather than adding each commit individually).  