When I first spun up my vagrant box, I found that grunt wasn't playing nicely with Include Media, the reason being that the version of Grunt configured in my Vagrant box wasn't the latest version. Rather than try and change the config for my vagrant box, I just set up grunt locally (with the latest version), and whilst working in vagrant, had another terminal window open where I'd run grunt from within the /Sites/{projectName} folder. N.b. also had issues on the previous personaldev setup, where we were using a different box to run the grunt command, as it had the latest version of grunt available on the box. 

Main thing was that I needed to install Grunt's command line interface globally, <http://gruntjs.com/getting-started>, using `sudo npm install grunt-cli -g`. 

