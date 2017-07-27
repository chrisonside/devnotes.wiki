#JavaScript & the DOM - Treehouse

Priorities and methods like alert() and location.href are variables which are part of the browser's global environment.

Global variables like this are  properties of a single global object - window

cosole.log(window) to see all of it's properties (you'll see the alert function and location object in the list)

This list of properties are all the controls that the browser gives you if you're using javaScript - think of it like a cockpit in an aeroplane with all kinds of methods available to you.

The document object is one you'll use most (DOM)

	document.getElementById('blah').style.color = 'purple';
	
>The DOM is a representation of a webpage that JavaScript can use. Changes that JavaScript makes to the DOM alter the web page.

The document is a global object representing HTML & content of a webpage. With javaScript you can select and change different parts of a webpage by interacting with the document.
	
>Unlike a map, the DOM is a live entity, so changes that javaScript make to the DOM, alter the webpage.

#Recap

* There is a global scope in the browser environment
* And there are a lot of global variables that exist before any javaScript is loaded
* The main global variable we work with is the document object - a global object representing the HTML & content of a web page...
* Which like all global variables in the browser environment is a property of the window object
* JavaScript uses the DOM to navigate and make changes to the webpage
* There is a basic two step sequence when controlling an element with javaScript. First select the element then you can either read or manipulate it.
* You can also ask an element to listen/respond to a user event.

>So interactivity with JavaScript involves three basic actions - selecting elements, manipulating elements, listening for user actions. 

