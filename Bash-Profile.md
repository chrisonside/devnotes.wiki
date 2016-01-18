#Bash scripts and Shells

A shell is a user interface that takes commands from the keyboard and sends them to the operating system. 
<http://www.imarc.com/blog/getting_started_bash_shell>

####Interacting with Bash shell on a mac

Bash is a Unix shell and command language.

Shell scripts are widely used in the UNIX world - they speed up repetitive tasks and simplify complex execution logic.

A terminal emulator (e.g. terminal) is often used to connect to a Shell. 

Terminal defaults to log you into a bash shell - so when terminal opens up and prompts us to type something, a shell is now open and we can start sending commands to the operating system. e.g. The Exit command will end a shell session. 

There are lots of builtin commands - A builtin is a command contained within the Bash tool set, literally built in. For example:  

* pwd (return working directory)
* ls
* cd
* touch

####Customising bash

First create the folder and files used to organise our Bash configuration and customisation. 

`mkdir ~/.bash`
// Create a hidden folder called bash in your home directory
`touch ~/.bash/{aliases,config,env}`
// Create three empty files inside the hidden bash directory

When a bash shell login session is started the ~/.bash_profile file is read and any commands within it are executed. 

This <http://www.imarc.com/blog/customizing_your_bash_shell> tutorial said to keep ~/.bash_profile simple - it should contain anything you want run when you first log into an interactive Bash Shell (i.e. when you open Terminal). To keep it clean, you can point it to check if a .bashrc file exists, and if so, execute the commands inside of it. So in the .bash_profile file: 

	if [ -f ~/.bashrc ]; then
    	source ~/.bashrc
	fi

Then in the .bashrc file you include everything that you want to run and execute in an interactive Bash session, like:

* aliases you use
* environment settings
* any configurations you want - whilst you could have all these in the .bashrc file, he split them into the three files created above (`touch ~/.bash/{aliases,config,env}`)






#Need to edit this, as this section is the older notes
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







####Bash tutorial on youtube

<https://www.youtube.com/watch?v=xv5_-rEmJ-E>

Create a bash file to play about in (e.g. bash-test), had to start bash file in a certain way, with a shebang, `#!/bin/bash`, then had `echo "Hello world"` in there. 

Back on command line, you have to `chmod +x bash-test` to make the file executable, and then run `./bash-test` to run the bash file (would print hello world in the terminal).

Bash scripts execute line by line, from the top. 

If you want you can set variables in your bash script
	
	HELLO="Hello world" (doesn't need to be in capitals but he chose to)
	echo $HELLO
	
####Tutsplus tutorial on bash for web dev

<http://code.tutsplus.com/tutorials/the-fundamentals-of-bash-scripting--net-32093>

Shell scripts are widely used in the UNIX world - they speed up repetitive tasks and simplify complex execution logic. 

In your bash file, the program loader will look for a shebang on the first line of the script and use the interpretor specified in it. So for bash it would be #!/bin/bash, but if you were creating a php script to run in console, it' dbe #!/usr/bin/php (or whatever the path to the PHP executable on your machine is). 

#####The /bin folder 
This is one of several places where unix-style binaries (that is, programs, or command-line commands) are kept. The programs in /bin include the more common and fundamental things that are used from the unix command line (e.g. ls and rm), as well as several shells (the programs that provide the command line itself) - e.g. Bash is a Unix shell and command language.

You can use `#!/bin/env/bash` instead of '#!/bin/bash' if you wanted to make your script work on as many systems as possible, as that will work on systems where the bash executable is not within /bin.

#####Echo

The output of a script is equal to whatever is outputted from your command in the bash script. But you can explicity write something to the screen if you want, using echo. 

####Loops

You can run loops, for example you could do the fizz buzz test. 

####Functions

You can include functions in your bash script. It's a scripting language after all.

Note that functions in Bash can only return integers. 

Example by tutsplus was:

	#!/bin/bash
 
	function isDivisibleBy {
    	return $(($1%$2))
	}
 
	for number in {1..100}; do
    	output=""
    	if isDivisibleBy $number 3; then
        	output="Fizz"
    	fi
    	if isDivisibleBy $number 5; then
        	output="${output}Buzz"
    	fi
    	if [ -z $output ]; then
        	echo $number
    	else
        	echo $output;
    	fi
	done
	