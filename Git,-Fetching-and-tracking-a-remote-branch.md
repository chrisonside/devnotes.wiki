##Fetching & working on a remote branch

`git fetch origin remote-branch-name`

`git checkout remote-branch-name`

`git push origin remote-branch-name`

##Alternative - creating local branch that tracks remote branch
The above didn't work in one case, so instead I set up a local branch that tracked a remote branch, as per <http://stackoverflow.com/questions/9537392/git-fetch-remote-branch>

`git checkout --track -b origin/remote_branch_name`

`git pull origin origin/remote_branch_name` - need this, otherwise I'll just be tracking the branch without pulling any files through from github.

Then when I'd finished making changes, I did `git push origin origin/remote_branch_name` - then I pull requested my changes into the remote branch I'd been tracking. 