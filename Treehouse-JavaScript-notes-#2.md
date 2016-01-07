#Treehouse javascript notes #2

JavaScript becoming a general purpose lanaguage

e.g. on server side with node.js, in electronics with devices like the vessel, and in cross platform smartphone app SDKs (software development kit) like titanium.

If you consider modern front-end web development, it's made up of content (HTML), style (CSS), and interactivity (javaScript). JavaScript unlocks the door to interactivity and what happens in the window. 

The browser has a special object called the window object, that contains lots of info about the current browser window, such as: 

* the current location
* the webpage/document
* the progamme/app code you've written

`When browser loads a webpage it creates 2 important objects`: 

* WINDOW (global object that everything hangs off)
* DOCUMENT (DOM, document object model, DOM tree - a treelike structure of nodes - each node is a HTML element, or a javaScript object that has properties and methods that can be accessed and used)

N.b. <http://www.w3schools.com/jsref/dom_obj_all.asp>
In the HTML DOM (Document Object Model), everything is a node:

* The document itself is a document node
* All HTML elements are element nodes
* All HTML attributes are attribute nodes
* Text inside HTML elements are text nodes
* Comments are comment nodes 


If you inspect the window object in the console (to cut through the chaff, only pay attention to the dark purple properties), you'll see that `the window`: 

* contains everything to do with the browser
* and the actual code that you've written in your app/website - `the window object is basically the global scope of your javascript programme`. 

So as well as retrieving browser specific properties like `window.location.host`, you could also retrieve programme specific properties like `window.name` (which if you've programmed your app correctly could return the user's name, like in treehouse)

If you want, you can manipulate variables off the window if it's in the global scope, neat trick, and great way to experiment with your code before actually adding it into your project: 

	window.name = 'chris';
	
	name
	// would now return "chris"

	//So you could have something like: 
	window.alert('Hi ' + name);
	
	N.b. window.alert is equivalent to alert(), as alert is a method on the window. 
	
The document is an object nested inside the window object: 

	window.document
	// Most people leave off the window, so for example they'd call document.body rather than window.document.body
	