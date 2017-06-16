#### Current tech stack

# CommonJS (design/loading pattern)

<https://www.leanpanda.com/blog/2015/06/28/amd-requirejs-commonjs-browserify/>

CommonJS and AMD are two different specs for creating modules in JavaScript.

Javascript, as is well known, has no native mechanism capable of managing dependencies between files. That is to say, it has no equivalent of Ruby’s require or Sass’s @import. For years, we’ve just sidestepped this limitation by making use of a mix of anonymous functions and the global namespace... 

##### Globals

	// Global pattern

	// calculator.js
	(function(root) {
		var calculator = {
			sum: function(a,b) { return a + b; }
		};
		root.Calculator = calculator;
	})(this);

	// app.js
	console.log(calculator.sum(1,2));
	
Drawback of Globals sidestep though, was that as no dependency tree was generated, the specifying of the ordering of inclusion of modules was up to the dev - which was easy to screw up, which led to `TypeError: undefined is not a function` error messages...

##### CommonJS
`Node.js got around this by using the CommonJS pattern` (specced by the CommonJS committee). This is straight forward and provides the required module encapsulation. 

The `require() function does a lot of legwork in CommonJS`, reading the content of specified local files, evaluating them and returning the content of the object module.exports. All the stuff not exposed to the module.exports object remains private. 

	// CommonJS pattern

	// calculator.js
	module.exports = {
		sum: function(a,b) { return a + b; }
	};
	
	// app.js
	var assert = require('assert'); 
	// So first requiring the https://nodejs.org/api/assert.html module
	var calculator = require('./calculator');
	assert.equal(3, calculator.sum(2,3));

However, the call to require is synchronous, so it is not well adapted to in-browser use. `Unfortunately, the fact that the call to require() is synchronous means that it is not well adapted to in-browser use, given that the dynamic loading of the Javascript file itself has to be asynchronous.`


#### Side note on require()

`Most programming languages / frameworks have a way to split your code into modules while developing and then bundle them together into a single "thing" when you execute. Node.js does this by using a require method.`
<https://www.quora.com/What-exactly-do-the-tools-Browserify-and-Babelify-actually-do-eg-in-conjunction-with-gulp>
`But browsers don't have this functionality, so Browserify was created to mimic this behavior and package your dependencies up to run in the browser using the same syntax.`


Note from <<http://stackoverflow.com/questions/9901082/what-is-this-javascript-require>

So let's first start with making the distinction between Javascript in a web browser, and Javascript on a server (CommonJS and Node). Server-side Javascript eliminates the web browser restriction and allows Javascript to call in various pieces of native code (like the Postgres library) and open sockets.

Note that require() is not standard javaScript - require() is actually built into Node.js to load modules. require() is a special function call defined as part of the CommonJS spec. In node, it resolves libraries and modules in the Node search path.


#### Further notes on CommonJS

<https://www.safaribooksonline.com/library/view/learning-javascript-design/9781449334840/ch11s03.html>

CommonJS modules put their functionality in the module.exports namespace and are usually included using require(pathToModule) in a server-side script. Loading them on the client cannot work the same way (require needs to be replaced, asynchronous considerations needs to be taken into account etc.)
<http://stackoverflow.com/questions/7576001/how-to-require-commonjs-modules-in-the-browser>

`The CommonJS module proposal specifies a simple API for declaring modules that work outside of the browser.`

From a structure perspective, a CommonJS module is:

* a reusable piece of javaScript
* that exports specific objects made available to any dependent code. 

Unlike AMD, there aren't typically function wrappers around such modules, so you won't see the define keyword for example.... 

So CommonJS modules contain two primary parts:

* A free variable named exports - this contains the objects a module wishes to expose to other modules
* A require function, that modules can use to import the exports of other modules. 

		// import the package/lib that this module depends on 
		var lib = require( 'package/lib' );

		// Behaviour for our module
		function foo() {
			lib.log( 'hello world' );
		}
		
		// Export (export) food to other modules
		exports.foo = foo;

Whilst CommonJS is supported by various loaders and frameworks, including Node on the server-side and curl.js in-browser, as per the notes above, CommonJS, which relies heavily on the require() function, which is synchronous, is not best suited to client-side development. Some devs opt for CommonJS when a module can be used in a server-side environment, and using AMD if that's not the case. 


##### AMD
As a response to the in-browser conundrum, `CommonJS defined AMD (Asynchronous Module Definition)`, an asynchronous variant for module loading which is far easier to use in-browser. 
	
	// calculator.js
	define('calculator', function(){
		return{
			sum: function(a, b) { return a + b; }
		};
	});
	
	// app.js
	define('app', ['calculator'], function(calculator){
		console.log(calculator.sum(1, 2)); // => 3
	});

Here, you:
	
	* define the modules using the define() function, where you can also specific your module name and also any eventual dependencies that the module requires [in square brackets]
	* Unlike require(), the AMD pattern allows for the dependencies to be loaded asynchronously (and then passed to the callback in the form of parameters, conserving their specified order through use of an array).
	
`AMD is less elegant than the Node.js CommonJS pattern, but was the only available option for browsers`

##### EMCASCRIPT6 proposes a solution:

	// calculator.js
	export function sum(a, b) { return a + b }

	// app.js
	import * as calculator from 'calculator';
	console.log(calculator.sum(1, 2)); // => 3

Note that the import keyword is set to synchronous, however the import mechanism could still be implemented in browsers (rather than just by Node.js or server side systems) - browsers would have to carry out a static analysis of the code prior to evaluating the body of JavaScript files, in order to clock any eventual import to be loaded upstream from the evaluation of the code itself.

##### State of play in 2015...
Until there is global support for the new universal ES6 syntax, a dev creating a JavaScript library needs to ensure their module is compatible with all three of the loading patterns - Globals, CommonJS and AMD. If your library supports all three it supports UMD, Universal Module Definition. Most libraries developed today do support UMD, and so can be used in any runtime environment, whether server side or client-side.

N.b. `runtime environment` - as soon as a software programme is executed, it's in a runtime state, where it can send instructions to the computer's processor and access the computer's memory (RAM) and other system resources <http://techterms.com/definition/rte>. When we write programs, we need to test it in the runtime environment, so software dev programs often include an RTE component that allows the dev to test the program while it is running - where we can track the instructions being processed, and debug any errors that arise. 

From <http://stackoverflow.com/questions/3710130/what-is-run-time-environment>

Distinguish RTE from Development Environments and Build Environments. You will tend to find a hierarchy here.

* Run - Everything you need to execute a program, but no tools to change it.

* Build - Given some code written by someone everything you need to compile or otherwise prepare an executable that you put into a Run environment. Build environments are pretty useless unless you can tests what you built, so they often include Run too. In Build you can't actually modify the code.

* Develop - Everything you need to write code, build it and test it. Code Editors and other such tools. Typically also includes Build and Run. 

So `which module loading mechanism should we use to write our client-side application`? Is AMD the only solution? And which module database should we use? There are various popular solutions... 

#### Browserify & NPM

Whilst `AMD (and require.js) + Bower` is popular, we are using the module loader and module database combo of `Browserify + NPM`. 

* Browserify (***unlike Require.js***) allows you to write your client-side application using CommonJS' synchronous loading (using Node.js)

* Browserify (***like Require.js***) puts a command line at your disposal & lets you parse modules starting from a given entry point (e.g. app.js) in search of occurrences of calls to require(). 

* Browserify effectively simulates a Node.js environment

		browserify app.js --outfile bundle.js

FINISH these notes on browserify!! 

 



# Node.js

Node.js is a server side platform, built on Chrome's JavaScript V8 Engine. 

It's an `open source, cross-platform (i.e. different O/S) runtime environment (RTE)` for developing server-side and networking applications. 

Node.js also provides a rich library of JavaScript modules which simplify the development of web applications.

Node.js applications are written in javaScript and can be run within the Node.js runtime on OS X, Windows, and Linux. 

Node.js is used to develop Input-output (I/O) intensive web applications such as video streaming sites and single page applications. 

<http://stackoverflow.com/questions/1884724/what-is-node-js>

`you might also use Node.js as a build tool, using npm modules to organise your code, Browserify to stitch it into a single asset, and uglify-js to minify it for deployment.`

Node gets installed at: 

	/usr/local/bin/node
	
You can test Node's REPL environment (read-eval-print loop):

	LONIPCG-22922L:~ creidy$ node
	> console.log('node is running');
	node is running
	undefined
	> .help
	break	Sometimes you get stuck, this gets you out
	clear	Alias for .break
	exit	Exit the repl
	help	Show repl options
	load	Load JS from a file into the REPL session
	save	Save all evaluated commands in this REPL session to a file
	>


#### Key features of Node.js: 

* Asynchronous and Event Driven

All APIs of the Node.js library are non-blocking (asynchronous). So a node.js based server never waits for an API to return data. The server just moves onto the next API and the Events mechanism within Node.js helps the server to get a response when it's ready. 

* The Node.js library is rapid

Due to the v8 Chrome JavaScript Engine it's built on..

* No buffering

Node.js applications never buffer any data - they simply output the data in chunks. 

* Single threaded but highly scalable. 

Node.js uses a single threaded model with event looping - traditional servers (like Apache HTTP Server) create limited threads to handle requests. Programs on Node.js can therefore deal with a higher number of requests.

 
## NPM - Node Package Manager

<https://www.sitepoint.com/beginners-guide-node-package-manager/>

Simply a way for developers to share javaScript code they've written to solve particular problems. 

They register that code at a public registry (NPM) - other devs can then download those javaScript packages and use them in their projects. 

If you're a dev depending on code from NPM, NPM makes it easy to check for updates and download updates when they are made.  

These bits of reusable code are called `packages/modules` - a package is just a directory with one or more files in it. 

Each package will have a package.json file, that will have some metadata about this package. 

A typical website will depend on tens or hundreds of packages. These are typically small packages - they all solve one problem and solve it well. 

It's common to build larger scale solutions out of these small building blocks (packages).

The module based approach is very common - whether you are pulling in packages from devs around the world, or getting your own team to write small modules that do one thing well. This also makes it easy to reuse code across projects. 

###### Different kinds of modules in NPM

1). Node modules

NPM started as the Node Package Manager after all, so you'll find lots of modules that can get used on the server side. 

2). Packages that add commands for use on your command line

3). Modules that can be used on the browser on the front-end. Such as Grunt or Gulp, which are both Node-based tools.

###### When people talk about NPM, they could be talking about:

* The NPM website (which lists the packages/modules)
* The registry itself - basically a massive database of information about packages that people are sharing
* The NPM client - installed on your computer, used to publish code up to the registry, or to install packages from the registry. 


## 2 key NPM modules - Babelify and Browserify

<http://egorsmirnov.me/2015/05/25/browserify-babelify-and-es6.html>

`To sum up, our code transformation looks like following:`

* We write code using ECMAScript6 capabilities including (but not limited to) ES6 module loading.
* Babelify translates this code to ES5-compatible code with require statements included.
* ES5 code with require statements is transformed to the version that is fully understandable by browsers by Browserify.


<https://www.quora.com/What-exactly-do-the-tools-Browserify-and-Babelify-actually-do-eg-in-conjunction-with-gulp>

#### Browserify further notes

`Browserify is a node project that will allow us to use common.js for our client-side javascript as well.` 

With Browserify, all we need to do is point out our client-side javaScript files, and Browserify will automatically package up all of the used modules and dependencies into one nice bundled file, that we can then send to the client. 

<http://browserify.org/>
Browserify lets you `require modules in the browser` by bundling up all of your dependencies. 

It aims to avoid having various `<script>` tag calls in your pages that might clash or be called in the wrong order. 

Browserify runs on Node.js or IOjs

	In your project:
	npm init 
	// (to create a package.son file)

	npm i browserify --save-dev
	// This installs browserify and saves it to our dev dependencies. So the next time we run `npm install` we'll get Browserify back again. 

	Browserify is now in our node modules and creates a binary within our browse rify/bin folder. 

	Then you add the following into your package.son file within "scripts" object:

	"scripts": {
		"build": "browserify app.js -o bundle.js"
	}
	// you don't need the full path as npm knows to search in the browserify bin.  
	// Then specify the file we want to be our entry point - i.e. the route of all our other modules. In this case we used app.js
	// Then which file we are going to write out to, after everything is bundled  and concatenated into a single file (bundle.js in this case).
	
	Now when we run `npm run build` it will call that command and build our `bundle.js`, and `this is the file that we will include in our index.html`. So now we are just calling one script tag, bundle.js, as opposed to loads of different scripts. 

Browserify goes through all your files and figures out the ordering for you, then gives you one file that you can include on your page. 

Browserify works really well with NPM, and jQuery is on NPM. So for example we'd type: 
	
	npm i jquery --save
	// This installs jQuery via NPM and saves to our dependencies, not our DevDependencies, as you'd get with --save-dev

In your app.js file, you could then do something like:

	var $ = require('jquery');
	// Browserify knows to look in the jQuery binary
	And then you can write jQuery code after this require('jquery') mention, for example
	$('body').append(...
	
As above, that code would work if you ran `npm run build` and then refreshed your index.html. 

However you'll likely get bored of running npm run build after your changes, so instead you can install a dev dependency called `watchify`

	npm i watchify --save-dev
	
As well as adding watchify to your devDependencies, you would also manually add into the scripts object (within your package.json) you would create a watch command as well. So: 

	"scripts": {
		"build": "browserify app.js -o bundle.js",
		"watch": "watchify app.js -o bundle.js"
	}

Now if you run `npm run watch`, it saves your changes without having to refresh the page. 

Other things you can use browserify for - compartmentalising your code. 

e.g. You could create a buttons folder, with buttons.js inside: 

	var $ = require('jquery');
	
	var button = $('<button/>').html('click me').on('click', function() {
		alert('test');
	});
	
	// This is the key line, saying what gets exported when this module is required. 
	module.exports = button; 		 


Then in your app.js, you could access that button with all the associated functionality. 

	var $ = require(jQuery)
	
	var button = require('.buttons/button.js')
	
	$('body').append(button);



<http://egorsmirnov.me/2015/05/25/browserify-babelify-and-es6.html>
Ok, let’s assume we now understand what Browserify does. But how Browserify relates to ECMAScript6?

It turns out that ES6 introduces long-awaited module support (learn more). Usage of modules leads to better-structured code and eliminates issues with the globally defined state.

Please note, that using of Browserify is not the only option - you could use a number of tools like JSPM, System.js, Webpack, require.js etc. 


`Browserify supports so-called transforms. These transforms will be executed for your code prior to running Browserify. It allows pre-processing of code before sending it to Browserify opening a lot of possibilities for developers.`
https://github.com/substack/node-browserify/wiki/list-of-transforms

There is a big list of various Browserify transforms. We are going to use babelify in order to transform our ES6 code to ES5 version. This ES5 version (with require statements) will be processed by Browserify later.


## Babelify 

So Babelify takes ES6 code and compiles it to ES5 so it can run in browsers that don't support ES6. So it's like a shiv. 

According to Babelify's NPM entry <https://www.npmjs.com/package/babelify>, there are no Babelify plugins included by default, and for it to be useful, you need to include some presets/plugins. 


## ESLint
You install ESLint via NPM. It's just a lint to make code more consistent and to avoid bugs. You simply install ESLint via NPM, & on a project basis you set up an ESLint config file (.eslintrc)- this performs a local installation of ESLnt and it's plugins. You can install ESLint globally but you'd also need to install any plugins globally. 

<http://eslint.org/docs/user-guide/getting-started>



## ES6



## Gulp

<https://css-tricks.com/gulp-for-beginners/>

Gulp is a task runner that helps with web development tasks. 

For example, in our workflow, Gulp is a task manager that can run our code through Browserify and Babelify when I make changes...

So Gulp is used for front end tasks such as: 

* Spin up a web server
* Reload the browser automatically when a file is saved
* Compile SASS to CSS
* Optimise assets like CSS, JavaScript, images etc. 

It's very powerful when it comes to building customised build processes. Particularly when you chain together different tasks into simple commands that are easy to understand and execute.

Gulp is often referred to as a build tool as it's used for running the tasks required to build a website. 

Gulp runs faster than Grunt, and it's configurations tend to be shorter and simpler than Grunt. 

#### Setting up a workflow with Gulp


Here's an example of how you'd set up a workflow in Gulp... 

* Install Gulp globally (you need Node.js on your Mac before you can install Gulp)

		sudo npm install gulp -g
		// Use node package manager to install Gulp. Mac users need sudo because they need admin rights to install Gulp globally. 

* Create a package.json file in your project root... 

		npm init
		// This creates a pacakge.json file for your project

The `package.json` file stores information about your project, such as the `dependencies used in the project` - Gulp is an example of a dependency. 

* Now we can install Gulp into the project itself (so no sudo required this time)

		nom install gulp --save-dev
		// --save-dev tells the computer to add gulp as a dev dependency in package.json

As well as Gulp being added as a dev dependency in package.json, Gulp creates a node_modules file, and a Gulp folder within this. 


#### Determine a folder structure 

Gulp can work with any folder structure, but it's good to map this out at the start. 

In <https://css-tricks.com/gulp-for-beginners/> he created a dist/ folder to contain all of his optimised files for the production site. 


#### Gulpfile.js

Gulpfile.js stores all of your Gulp configurations. 

First step is to require Gulp in the gulpfile.js. The require tells Node to look into the node_modules folder for a package named gulp. 

	var gulp = require('gulp')
	
The gulp package is found and assigned to the gulp variable. Now we can run a gulp task with the gulp variable. 

	gulp.task('task-name', function(){
		// you might use gulp.src() and gulp.dest() methods here
		// gulp.src() tells the Gulp task what files to use
		// gulp.dest() tells the Gulp task where to output the files post task
	});

Note that whatever you call the task-name, you can run this in the command line too. 

	gulp task-name
	

FINISH THESE!!! 

#### Preprocessing with Gulp




	
 
 



 










Progressive web apps
