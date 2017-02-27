
###Creating my own branch that effectively becomes master, until I merge that branch into master

Create my branch

	creidy@devboxdeets...:/mypersonadevlocation/projectname (master)$ git checkout -b example

Do an early push (so that others can work on the project or review my pull requests)

	creidy@devboxdeets...:/mypersonadevlocation/projectname  (example)$ git push origin example

Now I can branch off for each bit of work I do (then pull request them into my example branch): 

	creidy@devboxdeets...:/mypersonadevlocation/projectname  (example)$ git checkout -b pull-through-content

When I push that branch I've been working on, its: 
	
	creidy@devboxdeets...:/mypersonadevlocation/projectname  (example)$ git push origin pull-through-content

And I can then pull request my branch into my example branch - I'll need to edit the pull request, and set the base to make sure I'm pulling into example, and not straight into Master.
N.b. if my branch isn't showing up for some reason, or in general on Github if I want to compare my branch and the master, I can do a manual "New Pull Request", where I can set the base and then compare (and pull request if I want) the incoming code. 

After merging each bit of work into my example branch, to pull the latest changes:

	git pull origin example

Then when I'm totally happy, I can use github to pull request my example branch into master
