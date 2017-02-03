Sometimes we want to password protect a site - for instance if we're releasing a site to live but for testing purposes we only want the client to be able to see it at first.

Whilst web applications often provide their own authentication and authorization methods, the web server itself can also be used to restrict access. To do this, you need the Apache Utilities Package - this should already be installed if you're on a Mac (Mac OSX ships with Apache). You use a utility called htpasswd to create a password file that Apache will reference to authenticate users.

1). Create the .htpasswd file and create a new username entry in the .htpasswd file.  

	sudo htpasswd -c .htpasswd yourusername

2). You'll be prompted for your sudo password, followed by prompts to supply and confirm a password for the user you are creating in .htpasswd.

3). Note that if you want to create any additional users, just leave out -c. E.g.  
	
	sudo htpasswd .htpasswd anotheruser

4). If you check the .htpasswd file now, you'll see the encrypted password for each user.

5).  You then need to configure Apache to check the .htpasswd file before serving our restricted content. In the Directory settings of your Apache config file (e.g. etc/apache/vhosts.d/yoursubdomain.timeincsite.com.conf):  
	
	<Directory />
        Options FollowSymLinks
        AllowOverride None
        AuthUserFile /var/www/yoursubdomain.timeincsite.com/.htpasswd
        AuthGroupFile /dev/null
        AuthName EnterPassword
        AuthType Basic
        require valid-user
	</Directory>

If it's an HTTPS site, make sure to add the above to both the `<VirtualHost *:80>` and `<VirtualHost *:443>` sections of the vhost file.

6). Finally, you need to edit the spec.in file (which contains instructions that the Time Inc build system uses to create and install your project). In the `%install` section, add: 

	cp .htpasswd $RPM_BUILD_ROOT/var/sites/yoursubdomain.timeincsite.com/.htpasswd

8). You can now build your site and release it. You shouldn't need to restart Apache. When a user goes to the URL, they'll now be prompted to enter the username and password that you created.