#Widget breakdown

###Home directory

Composer.json and lock to pull in widget dev dependecies (we pull in various lints and phpunit)

READMEs, .gitignores

Then one main kick off php file for the widget that includes:

* Line of code to prevent direct access - if WPINC not defined, means access is not via WordPress, so exit
* Then this file kicks things off by requiring the inclusion of the core plugin class, that defines internationalization, dashboard specific hooks and public facing site hooks
* Also registers a dashboard activation/deactivation hook for the widget
* Finally kicks off the execution of the plugin

Note that everything in this widget is registered by hooks. We use a loader to execute all of the hooks with Wordpress.

Also the reason there are various blank index.php files in the different sections of the widget is because: 

>As a security measure, WordPress includes these index.php files to account for hosts that by default enable directory browsing. Including them makes sure that no one can see the list of files in that directory, which could let them know what plugins or versions you are running and thus give them some things to try to hack your site <https://wordpress.stackexchange.com/questions/114843/why-do-folders-have-empty-index-php-pages>

###The core plugin class

This looks to be where the heavy lifting goes on. This is where we create a new instance of the widget. So in here we:

* Set plugin name and version
* Load dependencies (from elsewhere in our widget folder)
* Define local (used by the internationalization partial)
* Register hooks for Wordpress dashboard (admin) and public facing side of the site
* We use a loader to execute all of the hooks with Wordpress.

When it comes to loading in dependencies from this core plugin class, we are referencing files elsewhere in our widget folder structure (e.g. admin class has it's own admin folder, made up of an admin class file and a partial to handle the view). 

* A loader class to orchestrate and execute the actions and filters of the core plugin
* i18n class to define internationalization functionality of the plugin.
* An admin class, to define the actions (and options) that occur in the Wordpress dashboard. 
* A widget class that defines the widget, so includes the plugin's CSS and JS for instance.

After requiring these dependencies, the core plugin class also:

* Grabs a New Loader instance
* Adds a wmpu_new_blog hook for when a new site is added to Wordpress (so that the plugin will be included)
* Says what should happen once a user activates or deactivates the plugin

###Admin class

This sits in the admin folder, and defines the actions and options that determine what is seen on the Wordpress dashboard. 

>The admin-specific functionality of the plugin

So after defining the plugin's id, name and version (for use in this folder of code), there is a `__construct()` function to kick things off. (__construct functions are used to define your constructor and get run automatically when we create an object from the class).

Within this constructor function we are using hooks like `add_action` to call functions like `add_options_page` in order to: 

* add an options page into Wordpress for our plugin
* add a menu item in the settings menu
* Also add an action link that points to our options page. 

In this file we also set the fields and labels for the settings menu.

We then call the partial in the admin class that renders the settings menu in the admin/dashboard. 

And there is also the functionality in here to grab options from the database (assuming this is settings input by the user)

###Widget class

So in here we are extending the base WP_Widget class:

>To create a widget, you only need to extend the standard WP_Widget class and some of its functions. That base class also contains information about the functions that must be extended to get a working widget. <https://codex.wordpress.org/Widgets_API>

In our product alert extension of the WP_Widget class, we set default values that will be used by our form (unless overridden by settings in Wordpress admin). 

Then the constructor function: 

* Set the classname and description (WHERE IS THIS USED?!)
* Instantiates the widget
* Loads localization files
* Inlcudes javaScript and CSS files
* It also adds a hook to refresh the widget's cached output with each new post.
* And registers admin styles and scripts, and site styles and scripts with Wordpress.

A `public function widget` is called which outputs the content of the widget. 

* So passing the arguments from the database settings (the collection of which was I think set up in the Admin class)
* Setting before and after widget text and HTML, and calling the view file from the widget/views folder (which gets populated with default values from this Widget class/values from the database).
* Also in the views is an `admin.php` file, which is the view file for the back-end form that appears on Wordpress.

There is also a `update()` function that processes the widget's options to be saved. So maybe the Admin class grabs the inital options from the admin section of the site, and then the Widget class handles further updates to the settings via the update() function. 
