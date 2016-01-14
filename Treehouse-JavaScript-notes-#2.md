#Treehouse javascript notes #2

###Interactive Web pages with JavaScript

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
	
#Documentation

No one central place for documentaiton, as all the browsers suppport it - but we are looking at the Mozilla Developer Network -> Web APIs & DOM. 

Depending on where the javascript langauge is being used (e.g. server side, electronics, mobile apps, websites), different things get exposed to it (hence why we are interested in Web API's & DOM documentaiton on the MDN)... Because we are using in javascript in the browser, we get special objects exposed to the javascript programming langauge, such as the window object and the document object. 

From MDN: 
`The Web offers a wide variety of APIs to perform various useful tasks. These can be accessed using JavaScript code, and let you do anything from making minor adjustments to any window or element, to generating intricate graphical and audio effects using APIs such as WebGL and Web Audio.`

The DOM is an API for the browser - it's not javascript, but rather a programmable interface that we can use javascript to interact with. 

`The DOM is an API that allows access to and modification of the current document. It allows manipulation of the document noe and element. HTML, XML and SVG have extended it to manipulate their specific elements.`

contined quote...

* The DOM is a programming interface... 
* that provides a structured representation of the document tree 
* & it defines a way that the structure can be accessed from programs so that they can change the document structure, style and content. 
* The DOM provides a representation of the document as a structured group of nodes and objects that have properties and methods. 
* Nodes can also have event handlers attached to them, and once that event is triggered the event handlers get executed
* Essentially, `the DOM connects web pages to scripts or progamming languages`

#####So, we can infer that there are 3 types of actions we can do to the DOM

Traversal
Manipulation
Events

####In the MDN...
We'll be focusing on the DOM interfaces documentation, in particular the following three sections of documentation: 

* Document
* Element
* Node


##To do checklist example

He started off writing the general problem (and the general solution)

Then psuedo code for the preparation - so the tasks he wanted to go through. 

Then on starting the perform step, he: 

* Wrote function names around each task (he didn't flesh out the functions just yet)

* He then declared the variables he'd need at the top of the page - methods used to set variable names included `getElementById('id-name')` and `getElementsByTagName()[0]` (although this second command is not stable, as if your element order changes, the code won't work). Interesting post about accessing elements (form elements in this stack overflow debates case, via direct access <http://stackoverflow.com/questions/2435525/best-practice-access-form-elements-by-html-id-or-name-attribute>)

* He then went onto looking at `events` (users trigger events in the browser when they press a key, or move their mouse, or press a mouse key etc) - `when event happens, you can provide code to run in the form of a javascript function` - these are known as `event handlers`. 

His layout in his js file was as follows, as he believes that variables and functions set up the stage for the rest of the code (and makes it easy to read, maintain and find things):   

1. Variables  
2. Functions  
3. Event handling (or wiring as he called it)  


#Making your code easy to read via variables

***If you are wondering about putting an extra line in to set a variable which makes your code eaiser to read, go for it - it's not about trying to make your code as skinny as possible, it's about making your code as easy to read and maintain for other developers.***


##To do list exercise - methods and properties used

Select elements:

	document.getElementById('id-goes-here');
	document.getElementsByTagName('li');
	document.getElementsByClassName('class-name');

Note that the `second two methods return a collection` of an element's (in this case the document's) child elements with the specified class/tag name, as a `NodeList object`. 

Combination of function expressions, and then calling those functions precisely (without brackets), following an event. 

	var editTast = function() {
		// Code goes here
	}
	
	`editButton.onclick = editTask;`	

Create elements:

* So you create an element on the document tag - keep it simple when specifying which element you want to create (just a string saying what type of element you want to create). For example: 

		var listItem = document.createElement('button');
		
* Then if you wanted to add text inside this NEW button: 

		var buttonText = document.createTextNode('Click me');

* Then you can join the two together: 

		listItem.appendChild(buttonText);
		
* Before finally appending the new button to the DOM: 

		document.body.appendChild(listItem);
		
You can add the child whereever your want in the DOM, likewise you can removeChild() too: 

		document.body.removeChild(listItem);

If you wanted to be more specific, you could do something like this, which would remove the list's first child node. You could capture the returned removed node if you wanted - whilst it wouldn't be part of the DOM anymore, you could reinsert it at a later time: 

		var list = document.getElementById('my-list');
		my-list.removeChild(list.childNodes[0]);

Modify elements that you've created, using the type property;
	
	checkBox.type = 'checkbox';
	editInput.type = 'text';

Edit text content of existing element - whilst the innerTExt property was targeted in the Treehouse notes, an argument kicked off as Firefox didn't support innerText:
	
	editButton.innerText = "Edit";
	
Reading up on it, looks safer (even if just changing the text content), to target the innerHTML property. 

	editButton.innerHTML = "Press me";
 	
Add a class name to an element - although this will override the existing className, unless you include the existing clasname in your value too (e.g. = 'existing-class new-class')so use this method sparingly.  

	editButton.className = 'your-classname';
	
To add a class name to an element, it's much better to target the classList property, and then use the add() method. 

	div.classList.add('new-class');
	
On that note it's better in javascript, rather than using something like: 

	if(listItem.className == "edit-mode"){
		// Do something
	}
	// This isn't great code, as className returns a string, and so this is not future proof, as if other developers add class names to the element in the mark up, you'd need to come back into this javascript and update this function to say "edit-mode new-classname"... 
	
Looking at MDN, it's much better to use then contains method:
	
	var containsClass = listItem.classList.contains("edit-mode");
	if(containsClass){
		// Do something
	}	

`element.classList itself is read-only`, `although you can modify it` using the `add()` and `remove()` methods, and there are also methods `contains()` and `toggle()` which you can call on it. 

We traversed the DOM upwards using the `parentNode` property - this is useful for instance in our to do list, as when the user clicks a button, you can traverse upwards to the parent node, then back down again (using the `querySelector() method`) to find the relevant input field.

	// Code would be here to begin with, registering a click for example
	var listItem = this.parentNode;
	var input = listItem.querySelector('input[type=text]');
	
As above, if you wanted to see if the parent had a certain class, it'd be: 

	// code above sets the context for 'this'
	var listItem = this.parentNode;
	var containsClass = listItem.classList.contains('selected');
	if(containsClass){
		// Do something
	}
	
The `querySelector() method` returns the first element that matches a specified CSS selector(s) in the document (via traversal and selecting it)
var anchor = listItem.querySelector('a');

On the event handling, he used: 
`addButton.onclick = addTask`;

The `reason there are no brackets at the end of addTask, is that you'd end up calling addTask straight away`, which we don't want. So leaving off the brackets gives you precision/control over timing of event handlers getting called. 

And also, he says that's why he used a function expression (var addTask = function(){...}) - as using an expression, made him less likely to mistakenly include the brackets when he calls addTask in his event handler. 

So in this example `addButton.onclick = addTask`, we are saying that the onclick property of the addButton element, returns the click event handler code.... `The onclick property returns the click event handler code on the current element`

####Why would you use addEventListener over onclick on some ocassions?

addEventListener allows adding more than a single handler for an event. If you had two onclicks on the same element, the second onclick would just override the first. Using addEventListener will bind two event handlers to one event, which is very powerful. So it's a better practice to use addEventListener and a more powerful way to add events to objects. 
	
He also used the children property: 

	var listItems = navigation.children;
