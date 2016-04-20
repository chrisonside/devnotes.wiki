Git merge

So once you've pulled the latest changes into master, go back into your branch and: 

	git merge master
	
Git will merge lots of the files automatically for you. Where there are conflicts though, it will flag these up in git for you to resolve.

When you're looking in files with conflicts, the Head to ====== section is your code, the stuff below is the master version which you're merging in (this is the other way round to rebasing).

After you've resolved these in your text editor, just commit those files, it pre-populates the commit message for you.