###SSH (Secure Shell)

Taken from <https://www.digitalocean.com/community/tutorials/ssh-essentials-working-with-ssh-servers-clients-and-keys>

<http://code.tutsplus.com/tutorials/ssh-what-and-how--net-25138>

`SSH is essentially using a network connection to get into Terminal on another computer` - by allowing you to access terminal on another machine (the server in my case), SSH cuts to the chase and gives you full control over that remote machine. 

`If you understand the power of Terminal and its direct connection to the inner workings of your local machine, then you understand the power of SSH`

With Macs, a version of OpenSSH comes preinstalled. If you type in `which ssh`, it'll spit back something like /usr/bin/ssh - if not, you need to install it. 

You need to make sure your target host has SSH enabled. SSH runs over port 22 by default - you can use a command line tool like nmap to ping your server to see if port 22 is open to incoming connections. 

It's likely that when you connect to a server, you already have access to the administrative interface for that server (I imagine we'd need to have that access, in order to set up a SSH key or password for my machine). Like if we were to ssh into our old team box to get to our personal dev area, or if we were to ssh into our vagrant box, or if we were to ssh into our production server to look at the server log.

So SSH is a secure protocol used as the primary means of connecting to Linux servers remotely. After connecting, all commands you type in your local terminal are sent to the remote server and executed there. You can execute commands, make changes and configure services remotely.

When you connect via SSH, you'll be dropped into a shell session (text based interface where you can interact with the server). Any commands you type into local terminal are sent through an encrypted SSH tunnel and executed on the server you're connected to.

When you connect through SSH, you log in using an account that exists on the remote server. And the remote server/machine must be running a piece of software called an SSH daemon.

SSH deamon listens for connections on a specific network port, authenticates the connection request and spins up the correct environment if the user provides the correct credentials. By default the SSH deamon on a server runs on port 22 (your SSH client will assume this is the port you want to connect to, unless you specify otherwise).

Following the client-server model, the computer you're connecting with must have an SSH client - another piece of software that knows how to communicate using the SSH protocol & can be given information about the remote host to connect to, the username to use and the credentials the SSH deamon will demand for authentication. The client can also specify details about the connection type they want to establish. 

Clients generally authenticate using passwords (less secure) or SSH keys, SSH keys being the most secure. Malicious users and bots will often repeatedly try to authenticate to accounts that allow password based logins. SSH keys are way more secure. 

Read <https://www.digitalocean.com/community/tutorials/ssh-essentials-working-with-ssh-servers-clients-and-keys> for how SSH keys work. 

You might want to connect to a server for various reasons: 
* Previously, our personaldev folders were hosted on a remote server, so we would ssh into them to do our dev work. 
* Or you might want to log into a preprod or prod server if you were troubleshooting, to look at the log files for instance.
 
####Setting up an SSH key in github

Check if existing SSH key. I didn't have one, despite github telling me otherwise. That was likely a legacy SSH that I set up though, for a different machine. 

Then https://help.github.com/enterprise/2.4/user/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/

Then went into github and updated my github account with the new SSH key - https://help.github.com/enterprise/2.4/user/articles/adding-a-new-ssh-key-to-your-github-account/

We should clone the SSH version from github from now on (as opposed to the default https). When it comes to pushing back to github, we need to change the remote to be ssh rather than https. You can either do this in the command line, or show the hidden files on mac OS X (so that they appear in finder) - http://ianlunn.co.uk/articles/quickly-showhide-hidden-files-mac-os-x-mavericks/ - after relaunching finder (alt + right click), you can now see hidden files. I could then go into the hidden .git file within my project, and edit the config file, replacing the https remote reference with the ssh version instead. I could then push.

