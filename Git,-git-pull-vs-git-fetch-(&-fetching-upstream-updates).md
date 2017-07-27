### git pull

`Git pull completes a git fetch, and then automatically does a git merge`. 

	git pull = git fetch && git merge
	
With git pull, it's context sensitive, so Git merges any pulled commits into the branch you're currently working in (without letting you review them first) - this can lead to conflicts.

### git fetch

`Whereas if you just do a git fetch then you'd need to do the git merge step manually`.

This is because git fetch means git gathers any commits from the target branch that don't exist in my current branch and stores them in my local repository, but without merging them into my current branch.

From SO:
'The local repository is a hidden directory (.git) including an 'objects' directory containing all versions of every file in the repo (local branches and copies of remote branches) as a compressed 'blob' file.'

Git fetch is useful if you want to keep your local repo up to date but are working on something that might break if you update your files (which git pull will do with its merge step).

From SO: 'One use case of git fetch is that the following will tell you any changes in the remote branch since your last pull... so you can check before doing an actual pull, which could change files in your current branch and working copy.'

	git fetch
	git diff ...origin

Useful quote on git fetch from <http://stackoverflow.com/questions/292357/what-are-the-differences-between-git-pull-and-git-fetch>

```git fetch only updates your .git/ directory (AKA: local repository) and nothing outside .git/ (AKA: working tree). It does not change your local branches, and it does not touch master either.```

 

### Process for fetching upstream updates

As per <http://stackoverflow.com/questions/7244321/how-do-i-update-a-github-forked-repository>

This used the git fetch method over git pull. This makes particular sense for situations where I'm pulling changes from an upstream as opposed to origin, as it might confuse Git if I'm trying to fetch and merge in changes from an upstream into a local master of a (forked) remote origin.

	# Add the remote, call it "upstream":
	git remote add upstream https://github.com/whoever/whatever.git

	# Fetch all the branches of that remote into remote-tracking branches,
	# such as upstream/master:
	git fetch upstream

	# Make sure that you're on your master branch:
	git checkout master

	# Rewrite your master branch so that any commits of yours that aren't already in upstream/master are replayed on top of that other branch:
	git rebase upstream/master
	
So on our puppet folder where I'd created a fork of the upstream repo, the above example worked fine. Then I just:

	git log
	# To check I had all the latest changes from upstream 
	# Then I made my changes in my local master
	# And then: 
	git push origin master
	# And then PR'd from my origin master into the upstream 