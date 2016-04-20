Check if existing SSH key. I didn't have one, despite github telling me otherwise. That was likely a legacy SSH that I set up though, for a different machine. 

Then https://help.github.com/enterprise/2.4/user/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/

Then went into github and updated my github account with the new SSH key - https://help.github.com/enterprise/2.4/user/articles/adding-a-new-ssh-key-to-your-github-account/

We should clone the SSH version from github from now on (as opposed to the default https). When it comes to pushing back to github, we need to change the remote to be ssh rather than https. You can either do this in the command line, or show the hidden files on mac OS X (so that they appear in finder) - http://ianlunn.co.uk/articles/quickly-showhide-hidden-files-mac-os-x-mavericks/ - after relaunching finder (alt + right click), you can now see hidden files. I could then go into the hidden .git file within my project, and edit the config file, replacing the https remote reference with the ssh version instead. I could then push. 

I've given my ssh key the same passphrase as my dev password. It might be that when I do a pull in terminal, mac will prompt me to save my passphrase in keychain, which might be a good idea (although not imperative if I remember my dev login).

