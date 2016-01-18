#Vagrant notes

When I normally SSH in (ssh dcs-dev-01 etc… ), I'm connecting to virtual IPC servers to do my dev work in my own personal dev environment.  

With Vagrant, I'm SSH'ing into Vagrant virtual boxes/servers instead. Only there is more freedom on these boxes, for instance I could kill the box and it wouldn't matter. We can also run Gulp on the Vagrant box to soup up our build process, allow for live in-browser updates etc. 

When we say virtual we mean running software on a server, as opposed to an actual physical server. 

N.b. I don't need to install git on my local machine, as when I SSH into another machine (in this case Vagrant as opposed to the IPC Servers), they already have git installed. 

When it came to git cloning the IPC Vagrant standalone project, As I didn't have XCode installed, I 'downloaded as Zip' the vagrant standalone file, and then dragged this folder into 'documents' on my machine.  I then cd into the node-standalone-vagrant-master folder and ran the command vagrant up. 

http://docs.vagrantup.com/v2/getting-started/up.html

N.b. This node-standalone-vagrant-master folder has a personaldev folder which ties up (via the 'vagrantfile' in the folder) with /nfs/personaldev/vagrant once you've ssh'd into vagrant - /nfs/personaldev/vagrant being the equivalent of /sites/personaldev/creidy. 

So to get a new project going after ssh'ing into vagrant, I went to /nfs/personaldev/vagrant and did as I would have done in /sites/personaldev/creidy:

git clone https://digital-github.bfb1.services.ipcdigital.co.uk/creative-media-digital/superdrug-hero-hunters.git
cd superdrug-hero-hunters
npm install (i.e. install node package manager dependencies)
composer install
./symfony project:permissions

Once that' s done, I can go and check out the URL for my site: 
http://sitenamegoeshere.vagrant.127.0.0.1.xip.io:8081/
So it's similar to my usual personal dev, except it's vagrant instead of credit

I also had to run the following to pull styles through on the site: 
gulp styles (wasn't working, so did the following two commands to install sass on my vagrant box)
gem install sass
sudo !!
gulp styles

Every morning I'll need to ssh into vagrant: 
cd documents/node-standalone-vagrant-master
vagrant ssh


Every evening I should vagrant halt or it'll keep on running all night


Setting up my bash_profile:

I needed to set up my git config and bash profile (also with the little touches to show which branch I'm in etc), so that all my details are correct when I do commits and push to github etc. 
In the future I should look at having them automatically pulled through so that I don't have to re-add them should my vagrant server crash. 

First off I created the bash_profile (vim ~/.bash_profile) on my new IPC admin logon (so just locally), and inserted the following:
# Works out which branch I'm in, then prints it
__git_ps1 ()
{
    local b="$(git symbolic-ref HEAD 2>/dev/null)";
    if [ -n "$b" ]; then
        printf " (%s)" "${b##refs/heads/}";
    fi
}

export PS1='\[\033[0;30m\]\u@$REALNAME\[\033[00m\]:\[\033[01;37m\]\w \[\033[0;32m\]$(__git_ps1)\[\033[00m\]\$ '

if [ -f ~/.git-completion.bash ]; then
  . ~/.git-completion.bash
fi


alias cddev="cd /sites/personaldev/creidy"
~
~
~
~
~
~
~

I then reloaded the file to show the changes: source ~/.bash_profile

So far this is only on my local machine though, so I needed to: 
1). Copy this bash profile into the personaldev folder in my local vagrant project (I did this as this folder is also accessible after I've ssh'd into the vagrant box)
chris@:~/documents $ cp ~/.bash_profile ~/Documents/node-standalone-vagrant-master/personaldev/

2). Then ssh in to my vagrant virtual server
chris@:~/documents $ cd node-standalone-vagrant-master/
chris@:~/documents/node-standalone-vagrant-master $ vagrant ssh

3). I could then move the bash profile from my vagrant project into the root directory (but now on the vagrant server, as opposed to just my local machine) 
mv /nfs/personaldev/vagrant/.bash_profile ~
(n.b. ~ means the root directory)

