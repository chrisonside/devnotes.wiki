#Chmod 777 & sudo su

So Chmod 777 is effectively what we're doing when we type ./symfony project:permissions into the command line after checking out a new project. I came across it on the newsletter manager tool project, which required you to manually chmod the cache and logs directories (more notes on that project below). 

<http://www.maketecheasier.com/file-permissions-what-does-chmod-777-means/>

Unix systems (including Linux and Mac OS X) come with a file control mechanism to determine who can access a particular file or folder and what actions they can do to it. There are two parts to the file control mechanism, namely Classes and Permissions. Classes determines who can access the file while the Permissions determines the kind of action the user can do to the file.

#####There are three Classes – Owner, Group, Others.

* The Owner is the usually the creator of the files/folders. In Linux, files or folders that you created in your Home directory are usually owned by you, unless you specifically change the ownership.
* The Group contains a group of users who share the same permissions and user privilege.
* Others means the general public.

#####Permissions

As for permissions, there are 3 type of actions that you can perform on a file/folder. You can either read, write or execute.

* Read – You can only view the file, but cannot modify the content of the file. When applied on Folder, you can only view the files in the folder, but you can’t delete from or add files into the folder.
* Write – You can edit and modify the file. For Folders, you can delete and add files into the folder.
* Execute – Execute is mainly used when you need to run the file (commonly used when you need to run a script).

**When you combine the Classes and the Permissions, you will be able to control who can access the file and what actions they are able to do with it.**

With the basic understanding of the Classes and Permissions, let’s delve into it further and see how the “777” or “775” come about.

######In short:
* Read is equivalent to ‘4’.
* Write is equivalent to ‘2’.
* Execute is equivalent to ‘1’

What about the 3 digits ‘777’? Well, the first digit is assigned to the Owner, the second digit is assigned to the Group and the third digit is assigned to the Others. So for a file with ‘777’ permission, everyone can read, write and execute the file. 

777 – Everyone can read write and execute. In a web server, it is not advisable to set ‘777’ permission for your files and folders as it allows anyone to add malicious code to your server. However, in some cases, you will need to set the 777 permissions before you can upload any file to the server (For example, uploading images in WordPress)

####Example when working on the Newsletter Manager tool

	To get the project running you will need to take the following steps:

	Get the projects vendors, run 'composer install' from the root of the project. Note that you will need to be on a box that has composer in it's path (such as Southbank 03 and 04).
	Chmod the cache and logs directories, use your account (no need to sudo) and simply chmod them to 777.
	To clear the cache after accessing the project via the web you will need to sudo su to apache.


So I ssh'd into creidy@southbank-dev-p02-web-01 (this had composer in its path), and then cd into the creidy/ipc-sites-newsletter-manager/app folder, then ran `ll`. Then `chmod 777 -Rf cache` followed by `chmod 777 -Rf logs` on the next line. Then when I ran 'll' again, it displayed a bunch of files and confirmation that creidy had users permissions. 

Then when I was working on my project, I needed to sudo su to apache. 
1. The first step is find which username apache has on your box
2. Then sudo su apache
3. Then delete the contents of the cache folder
4. Then exit to return to your own user

Notes on 1.
valtercunha
the easiest way is probably to do a ll on /var/www  
the owner of the folders there is probably apache
or root


valtercunha

[4:56 PM]
vcunha@bfb1-065|inspiremm-dev-web-01:/nfs/personaldev/vcunha/ipc-sites-nme $ ll /var/www/
total 120
drwxr-xr-x  2 root   root   4096 Jul  7  2014 00_default
lrwxrwxrwx  1 root   root     10 May 27  2011 admin -> /nfs/admin
drwxr-xr-x  6 root   root   4096 Jul 27  2011 blogs.whatsontv.co.uk
drwxr-xr-x  4 root   root   4096 Jun 12  2014 comments.nme.com
drwxr-xr-x  3 root   root   4096 Jun 11  2014 comments.nme.com--apacheconf
drwxr-xr-x  5 root   root   4096 Apr 20  2012 facebook.nmevideo.com
drwxr-xr-x  3 root   root   4096 Apr 18  2012 facebook.nmevideo.com--apacheconf
drwxr-xr-x  6 root   root   4096 Mar 20  2012 fggcma.ipcmediasecure.com
drwxr-xr-x  3 root   root   4096 May 12  2014 fggcma.ipcmediasecure.com--apacheconf
drwxr-xr-x  2 root   root   4096 Mar 20  2012 fggma.ipcmediasecure.com
drwxr-xr-x  6 root   root   4096 May  1  2014 ignite-cma2
drwxr-xr-x  6 root   root   4096 Nov 20 10:12 ignite-cma3
drwxr-xr-x 26 root   root   4096 Apr  3  2014 ignite-global
drwxr-xr-x  9 root   root   4096 Nov 18  2013 ignite-lib
drwxr-xr-x  8 apache apache 4096 Aug 13 08:52 ipc-includes
drwxr-xr-x  3 apache apache 4096 Dec  5  2013 ipc-sites-apache-assets
drwxr-xr-x  3 root   root   4096 Apr  2  2014 ipc-sites-apache-snippets
drwxr-xr-x  3 root   root   4096 Feb 17  2014 liveblog.nme.com
drwxr-xr-x  3 root   root   4096 Apr 28  2014 liveblog.nme.com--apacheconf
drwxr-xr-x  6 root   root   4096 May  1  2014 mbcma.ipcmediasecure.com
drwxr-xr-x  3 root   root   4096 May  1  2014 mbcma.ipcmediasecure.com--apacheconf
drwxr-xr-x  3 root   root   4096 Mar 28  2014 prm
lrwxrwxrwx  1 root   root     13 May 27  2011 rewrites -> /nfs/rewrites
lrwxrwxrwx  1 root   root     20 Nov 27  2012 symfony -> /opt/ipc/lib/symfony
drwxr-xr-x  8 root   root   4096 Jul  8  2014 www.nme.com
drwxr-xr-x  3 root   root   4096 Aug  6 12:42 www.nme.com--apacheconf
drwxr-xr-x  6 root   root   4096 Mar 21  2012 www.nmevideo.com
drwxr-xr-x  7 root   root   4096 May  1  2014 www.nuts.co.uk
drwxr-xr-x  3 root   root   4096 Nov 25  2013 www.nuts.co.uk--apacheconf
drwxr-xr-x  6 root   root   4096 Mar 26  2013 www.uncut.co.uk
drwxr-xr-x  3 root   root   4096 May  1  2014 www.uncut.co.uk--apacheconf
drwxr-xr-x  5 root   root   4096 May 15  2014 www.whatsontv.co.uk
drwxr-xr-x  3 root   root   4096 Apr 28  2014 www.whatsontv.co.uk--apacheconf


valtercunha
this is on my box
most of them are owned by root
but 2 folders are owned by apache
so apache is the username for apache on my box