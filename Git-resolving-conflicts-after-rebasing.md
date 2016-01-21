
#Conflicts in GIF (e.g. when trying to rebase master)

1) Look at the GIT message to see where the conflicts are. 

* The bit between <<<<<<HEAD and ======== is what's in master. 
* The code between ====== and >>>>>>>>> is the commit you're trying to add on top of master (the commit message will be listed next to >>>>>>>>).

2) Go and change those files - take out unwanted or duplicate code. Also the >>>>> symbols. Save those files. 

3) When you're happy: 
git status - to check what you've updated
git add - to add those updated files
git rebase --continue
git push yourbranchname



###Renamed files

Git is clever enough to clock when files have been renamed
http://stackoverflow.com/questions/30332637/git-rebase-master-resolving-conflicts-after-files-on-origin-remote-master-were/30346469#30346469

Actually I had attributed this conflict to the wrong thing.  I thought the conflict flagged by Git was related to updated file names on the origin remote (compared to my local dev branch file names). However, Git is smart enough to detect renames as it keeps track of content, and will make an educated guess that my local file is simply a rename by looking for similar files in previous revisions. 

So long story short, whilst I'd been stressing about the flagged file's name, actually all Git cared about was me fixing the conflict in the content. Once that conflict was resolved and I'd done a git add for that file, I was able to continue with the rebase. 


###Renaming files locally

http://stackoverflow.com/questions/5551556/changing-file-names-in-git-repo

In each commit, git records the state of your source tree, rather than whether there was a rename (or whatever) that produced that state. So, if you just rename a file normally (rather than with git mv), the output of git status will be something like:

	//On branch master
	//Changed but not updated:
	//(use "git add/rm <file>..." to update what will be committed)
	//(use "git checkout -- <file>..." to discard changes in working directory)
	deleted:    foo.txt

	//Untracked files:
	//(use "git add <file>..." to include in what will be committed)
	bar.txt
	//no changes added to commit (use "git add" and/or "git commit -a")
	//If you then decide that you want to record the state of the tree with that file renamed, you can stage that change with:
	git rm foo.txt
	git add bar.txt

... then git status will show you:

	//On branch master
	//Changes to be committed:
	//(use "git reset HEAD <file>..." to unstage)

	renamed:    foo.txt -> bar.txt

... and you can commit that with git commit as usual:

	git commit -m "Renamed foo.txt to bar.txt"

The important point is to bear in mind is that when git tells you that a file has been renamed when you view history, that's because it has worked out that rename must have happened by comparing the state of the tree from one version to another - it doesn't mean that a rename operation was recorded in the history.
