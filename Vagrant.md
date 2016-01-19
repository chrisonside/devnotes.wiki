#Vagrant notes

When used to SSH into boxes in order to do some dev work, I was connecting to virtual company servers to work in my personal dev environment.

With Vagrant, I'm spinning up and ssh'ing into a Vagrant virtual box/server on my machine instead. There is more freedom on these boxes, for instance I could kill the box and it wouldn't matter. We can also run Gulp on the Vagrant box to soup up our build process, allow for live in-browser updates etc. 

When we say virtual we mean running software on a server, as opposed to an actual physical server. 

N.b. I don't need to install git on my local machine, as when I SSH into another machine (in this case Vagrant, previously the virtual company server), they already have git installed.

See my secure notes for how I got Vagrant configured that time, such as tieing up the vagrant boxes with my /Sites folder. 

Previously I had to do things like install SASS on my virtual box, but I think with the new configs this is now included when I spin up a vagrant box. 

Every evening I should vagrant halt or it'll keep on running all night