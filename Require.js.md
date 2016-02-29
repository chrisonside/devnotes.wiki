RequireJS

Popular JavaScript module and file loader which is supported in the latest versions of popular browsers. 

So in requireJS we separate modules which each handle a single responsibility. 

And dependencies need to be configured when loading files. 

In your template, you'll need: 

	<script data-main="scripts/main" src="scripts/require.js"></script>


This is the only code required to include files using requireJS. The data-main attribute defines the initialisation point of the application, in this case main.js

RequireJS will in this case now use main.js to look for other scripts and dependencies. 

Then in main.js you might have: 

	require(["purchase"],function(purchase){
		purchase.purchaseProduct();
	});

In RequireJS al code is wrapped in require() or define() functions. 

* First parameter specifies dependencies (no need for file extensions as requireJS only considers .js files)
* Second parameter is an anonymous function which takes an object that is used to call the functions inside the dependent file. 

If you have multiple dependencies, you can load them using the following syntax: 

	require(["a","b","c"],function(a,b,c){ });

e.g. 

	requirejs(['switcher', 'doubleclick', 'exits', 'politeload', 'custom'], function (Switcher, Doubleclick, Exits, PoliteLoad, Custom) {
