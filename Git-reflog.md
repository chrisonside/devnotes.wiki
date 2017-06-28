# Git - reflog

[Using this oh shit git guide](http://ohshitgit.com/), I just wanted to go back a commit and then repush up to the github repo.

	git reflog
	// Then choose which index I wanted to go back to
	git reset HEAD@{whichEverIndexNumberIChose}

You don't need to do git commit again. 

In my case I just needed to force push again

	e.g. // if pushing to master... git push origin master -f
	