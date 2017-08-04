>A bin folder is a directory that contains executable, or runnable, programs. Executable files are called “binaries,” hence the directory name.
<http://christinabergey.com/blog/2013/08/creating-a-bin-folder-on-mac-or-linux-systems/>

You might have a bin folder in a project, for instance a bin folder containing jenkins, composer, wordpress, or lint scripts (i.e. runnable programs). 

Or if you ssh'd into an AWS box hosting our Wordpress CMS, there was the option to drill down to the Wordpress file in the bin folder and then interact with the WP CLI.

Another common place for a bin folder is on your machine at `/usr/local/bin` - some programs create this folder when they are installed, to store their executable files in there. In my `usr/local/bin` I have lots of such executable files, such as composer, vagrant, docker, npm, firebase, gulp, vBox, browserify etc.

[This girl](http://christinabergey.com/blog/2013/08/creating-a-bin-folder-on-mac-or-linux-systems/) also created a  `~/bin` folder where she could store her own helpful scripts. 

You want to be able to type your script's name (that sits in your bin folder) from any directory on your Mac and for it to run. Which is where the $PATH Unix environmental variable comes in... Say you did create your own `~/bin` folder, and inside this bin folder you had `chrisScript`, which you wanted to run from anywhere:

* first you'd have to add this new bin folder's location to $PATH. (if you `echo $PATH` you can see the various bin folders already added to the $PATH Unix environmental variable (they are separated by a colon).)
* you'd have to use the `export` Unix command a couple of times. First to add the new bin folder to the $PATH variable - `export PATH=$PATH:$HOME/bin` - this uses another Unix environmental variable of $HOME.
* To make the change permanent though, you'll need to put the same export line into `~/.bash_profile`, a shell script that runs every time Terminal starts. 
* If you don't put the export line into the `~/.bash_profile`, then when you relaunch terminal, the $PATH variable won't include the export line. But putting it into `~/.bash_profile` means that `every time Terminal starts`, the export is added to $PATH. 

So now, whichever directory you are in, if you type the script name (chrisScript), the Mac looks for an executable program with that name in all of the directories specified in $PATH. 

 



