`vim ~/.bash_profile`

This will use the text editor vim to go into your bash profile (the profile used when you connect into a dev box). If the file doesn't exist, vim creates it for you, though it'll be empty in that case and you'll have to fill it out. 

If you **make any changes** in the bash profile - e.g. an alias change, you then need to reload the file: 
`source ~/.bash_profile`

You can also type alias in terminal to see which alias you have set up. 

When we type in: 
vim ~/.bash_profile
We are basically saying tilde (which takes us back to the head directory), and then go into the bash profile for this user. 
If you just typed cd ~ this would just take you back to your head directory too. 

ls -la 
List everything, including the hidden files, such as my .bash_profile, .bash_history, .gitconfig

I can use Rich's git notes to configure my terminal to show which git directory I'm in: 
https://gist.github.com/rpullinger/5661631

Add Branch to your command prompt

Add this function to your ~/.bash_profile

__git_ps1 ()
{
    local b="$(git symbolic-ref HEAD 2>/dev/null)";
    if [ -n "$b" ]; then
        printf " (%s)" "${b##refs/heads/}";
    fi
}
You can then use this when you set your PS1 prompt value.

export PS1='\[\033[0;30m\]\u@$REALNAME\[\033[00m\]:\[\033[01;37m\]\w \[\033[0;32m\]$(__git_ps1)\[\033[00m\]\$ '

However, @$REALNAME is an IPC box thing, so it might not work. I might have to swap that out - look at how others do this online. 
But the main thing to takeaway is that this is all done in the ~/.bash_profile. 

Also here is a list of the aliases which Rich has set up (I can put these into my bash profile too)
https://digital-github.bfb1.services.ipcdigital.co.uk/rpullinger/dotfiles

