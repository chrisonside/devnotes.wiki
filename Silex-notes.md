Hanna downloaded it via composer, which amongst other things creates a vendor folder and like NPM injects all of the dependencies, which in Silex's case, will be things like Silex, Symfony, Twig, Pimple etc.

You can use any folder structure you want. I created one from looking at how other people structured theirs - then you just run `composer require silex/silex "~2.0"` in the project directory and it fires several success messages like:

./composer.json has been created
Loading composer repositories with package information
Updating dependencies (including require-dev)
Confirmation of all of the dependencies getting installed
Writing lock file
Generating autoload files


Silex will look for index.php file (we had this within our Web folder). You could whack all your logic code in index.php if you wanted, but makes more sense to separate things (e.g. into a file like app.php). So in your index.php file you just require your app.php file, and then do $app->run() to run the app when requests come in. 

In the app.php file which is required into the index.php, you'd just bootstrap Silex as er the Silex documentation, and create your routes so that incoming requests are directed to the right place. 

There is also an .htaccess folder in there, but this relates to vagrant. Vagrant doesn't have an vhost file like the live servers do, so the .htaccess folder is in this case just a 'vhost lite' file.

The build files in our projects are Time Inc specific and relate to Jenkins, so I wouldn't need them in my projects. 

src was a folder created to handle the WADE hook up. 

