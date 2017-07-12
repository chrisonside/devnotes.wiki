### 1). In the app.php file

##### Create a Symfony response object
This holds information to be sent back to the client from a given request:

	use Symfony\Component\HttpFoundation\Response;

##### Cache all the responses sent from the app, in both CloudFront and the browser.

	$app->after(function (Request $request, Response $response) {
    	// Max time response will be cached is 10 + 5 = 15 min
    	$response->setSharedMaxAge(600); // Response cached for 10 min in CloudFront
    	$response->setMaxAge(300);       // Response cached for 5 min in browser cache
    });

So if we update an article on WADE, it will take up to 15 minutes for the changes to show through.

##### Fetch cached Twig templates    
When requests do hit our app, rather than render new Twig templates for each request (which would take more time), grab cached versions from the cache folder instead. 

The cache folder is updated each time a developer updates a twig template file.

	$app->register(new Silex\Provider\TwigServiceProvider(), array(
    	'twig.path' => __DIR__.'/views',
    	'twig.options'    => array(
        	'cache' => __DIR__ . '/cache',
        ),
    ));

### 2). Create the cache folder (with an empty .keep file)

So we create an empty cache folder (app/cache), which Silex can then populate with cached Twig template files.  

As the cache folder is required in our project, we want to push it to Github (as Jenkins builds from Github). But as Github cannot track empty folders, we `add an empty .keep file` within app/cache. 

### 3). Update your .gitignore file:

	!/app/cache/
	/app/cache/*
	!/app/cache/.keep
	
I.e. ignore everything inside the /app/cache folder, except for the empty .keep file.

### 4). Update the Vhost file, to cache static assets

To avoid the user having to re-download static files (such as videos, images, js, css, web fonts etc.), we can cache these files on their browser for longer periods. 

## Gotchas:

* You need to rename static files if you update them or the cached file will continue to display (unless the cache expiration date for that file has passed). 
* So add cache busters to JS and CSS files (automatically via Gulp), and if you want to update a video or image in a WADE article, you'll need to give the new video or image a different name to the original file.

In the vhost file, within both `<VirtualHost *:80>` and `<VirtualHost *:443>`, 

	# GZIP all the things
    #####################################################################
    <ifmodule mod_deflate.c>
        AddOutputFilterByType DEFLATE text/text text/html text/plain text/xml text/css application/x-javascript application/javascript image/svg+xml
    </ifmodule>

    # Expiration configuration

    ExpiresActive On

    # 1 YEAR
    <FilesMatch "\.(flv|ico|pdf|avi|mov|ppt|doc|mp3|wmv|wav)$">
    Header set Cache-Control "max-age=31536000, public"
    </FilesMatch>

    # 1 MONTH
    <FilesMatch "\.(jpg|jpeg|png|gif|swf)$">
    Header set Cache-Control "max-age=2628000, public"
    </FilesMatch>

    # 1 MONTH
    <FilesMatch "\.(txt|xml|js|css)$">
    Header set Cache-Control "max-age=2628000, public"
    </FilesMatch>

    # 1 MONTH - Media files
    <FilesMatch "\.(ogg|bmp|gif|svg|mp4|ogg|webm)$">
    Header set Cache-Control "max-age=2628000, public"
    </FilesMatch>

    # 1 MONTH - Web fonts
    <FilesMatch "\.(eot|woff|woff2)$">
    Header set Cache-Control "max-age=2628000, public"
    </FilesMatch>



### 5). Git commit message

Once you've made the above changes in your project:

	Add cache configuration  
	- Static Files  
	- CloudFront  
	- Twig templates  

### Caching use case examples 
 
##### A user requests a page for the first time

* As no browser cache exists, a request is made to CloudFront. 
* If CloudFront has a cached version of that page (where the 10 minutes cache control response header hasn't expired), CloudFront returns that cached page to the browser. 
* The user's browser then caches the page for 5 minutes - if you look at the response headers in Inspect Element then you'll see key response headers like `Cache-Control: max-age=300...` and `Date: Wed, 07 Sep 2016 13.35...` which timestamps the response. 

##### If a user returns to a page: 

* If the user returns to a page within 5 minutes, they'll see the cached version of the page.
* Otherwise, the max-age will have expired, and a new request will be made to CloudFront. 

##### If a request is made to CloudFront, but it doesn't have that page (or it does, but the 10 mins max age has expired)

* CloudFront makes a request to our app.
* Our app.php file fetches the twig files from the app/cache folder. 
* The response is sent to CloudFront, which caches a version of that page (for up to 10 minutes).
* The response is then sent onto the user who made the request, and cached on their browser (for up to 5 mins).

