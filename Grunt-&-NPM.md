When I first spun up my vagrant box, I found that grunt wasn't playing nicely with Include Media, the reason being that the version of Grunt configured in my Vagrant box wasn't the latest version. Rather than try and change the config for my vagrant box, I just set up grunt locally (with the latest version), and whilst working in vagrant, had another terminal window open where I'd run grunt from within the /Sites/{projectName} folder. N.b. also had issues on the previous personaldev setup, where we were using a different box to run the grunt command, as it had the latest version of grunt available on the box. 

Main thing was that I needed to install Grunt's command line interface globally, <http://gruntjs.com/getting-started>, using `sudo npm install grunt-cli -g`. 

#NPM
Grunt wasn't working when I ran the grunt commmand on a project I'd just got set up and working. The error message was Fatal error: `Unable to find local grunt`. This was because I hadn't run `npm install` on my project. NPM install looks in the `package.json` file to see what dependencies need to be fetched, such as grunt  itself, and various grunt plugins, like grunt-autoprefixer. Running npm install fetches everything required on that side of things, and I can now run grunt. 

####Grunt watch
This wasn't working at first as Sass wasn't installed. So I installed it globally, going to my home directory and then `sudo gem install sass`.

