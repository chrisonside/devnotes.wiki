#Working off the same remote branch

Say we'd created a new branch in github called Phase3, which was effectively our master for this phase of the project, which we'd all work off. 

I'd check out the whole project, and after composer install, project permissions and clearing the symphony cache, I'd git checkout into my local version of the Phase3 branch.

Then I'd branch off to do my work, e.g. git checkout -b phase3-add-styling. 

If in the meantime John pushed some work to the remote Phase3 branch, I could git checkout back into my local Phase3 and git pull (git pull pulls in the latest from the corresponding remote branch, for whatever branch you are in currently in your local). You'd then checkout back into your phase3-add-styling branch and git rebase phase3. 

When it came to pushing your branch to github, git push origin phase-3-add-styling. 

And finally, alter the pull request so that you're pulling from your new branch into the phase3 branch on github. 

After everyone had finished their work we'd finally merge phase3 into master on github.   