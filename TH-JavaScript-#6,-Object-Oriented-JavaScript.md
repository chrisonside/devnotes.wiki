## Treehouse - Object Oriented JavaScript

This course on objects covers:

* Adding functionality to objects using methods
* Constructing our our objects using constructors
* Sharing functionality through prototypes

An object is:
* a container for values in the form of **properties** 
* and functionality in the form of **methods**

Methods on objects can return values:
	
	document.getElementById('header');
	
But methods on objects (e.g. log in this case) don't have to return anything at all, they can just perform an action instead:

	console.log(h1.innerHTML);

Properties can be accessed or assigned - so getting or setting. 

Objects are everywhere in javaScript, and javaScript is everywhere - in web browsers on the client side, in nodeJS on the server side, and even now in embedded electronics.

There are three distinct kinds of objects

1. Native Objects in javaScript

e.g. Number, String, Array, Boolean, Object (constructor), Date, Function (Math object is a global object, not a native one. The new keyword cannot be used on Math, like it can on the native objects).

So native objects like Array for instance, are objects that are available in both the Web Browser and in Node.js. 

2. Host Objects in the host environment (e.g. the Browser)

e.g. window, document, console, XmlHttpRequest, Element (like the HTML element being returned from the getElementById method, where you can update the element's content via the innerHTML property for instance)

3. Your own Objects

The objects you create in your programming

* Anything you like, that is needed for your application
* E.g. tasks in a to-do list, or characters in a game

Objects in our programming allow us to model things that we have & use in real life. All real world objects share 2 important characteristics:

1. State 
2. Behaviour

#### State & Behaviour

`So the state of an object is stored in its properties, and an objects behaviour is stored in its methods.`

The state of an object refers to the condition of all values at a particular point in time. E.g. is a radio on or off. 

`You can change the state of an object when you change the value of the properties - either directly, or through a method call.`

By creating an object in code you are doing two important things:

1. It allows you to hide the complexities of how things actually work from the developer using your object
2. It's also great for organising your code, so keeping everything together for that particular object is known as encapsulation. 

e.g. when you use methods like getElementById on the document object, you don't know how the browser does it, you just know that you pass in a string, and you get an HTML element returned. 

Similar with a radio, you know that to change the station, you move the dial, but you don't know (or need to know) exactly how the radio is doing it. `The method as to how to change the radio station has been exposed to you, and that's all you need to know`.

## Object literals

All key names are strings, but you don't need quote marks around them as the javaScript interpreter is clever enough to interpret the keys as strings anyway, as long as they are valid variable names. 

As all keys are strings, if you wanted to use a non valid variable name (e.g. one that started with a special character or that had spaces in it) you could use quote marks on that particular key name - as keys are strings, that'd work fine too. 

	var person = {
		name: 'Chris',
		treeHouseStudent: true,
		'full name': 'Chris Reidy'
	}

Note that if you do have a key that has spaces or starts with a special character, you can only access its value using bracket notation. 

But wise to stick to valid variable names for your keys!! Then you can use shorter dot notation syntax and won't have to worry about quote marks. 

## Adding a method to an object

var dice = {
	roll: function(){
		var sides = 6;
		var randomNumer = Math.floor(Math.random() * sides) + 1;
		console.log(randomNumber);
	}
}

Whilst you could have used a named function in your object literal:

	roll: function rollDice() {...}
	
It's much more common to use anonymous functions to define methods in object literals. 

You could then go into your console on your web page for instance, and type `dice.roll`

In this dice object literal above, the `sides property is in the scope of the roll method and cannot be accessed programatically`. If you wanted to move the sides property into an accessible property: 

	var dice = {
		sides: 6,
		roll: function(){
			var randomNumber = Math.floor(Math.random() * dice.sides) + 1;
			console.log(randomNumber)
		}	
	}
	
You can reference sides from within the roll method, via dice.sides or this.sides. If you just had sides, it'd look in the roll function for the sides variable, and after that, the global scope, then return an error when it couldn't find it.

`this` keyword is a better way to reference object properties from object methods. If you had a big object, where for instance you reference dice.sides several times, if you wanted to update the name of your object literal from var dice to var diceWithSixSides, you'd have to then modify all mentions of dice.sides too, which would be a pain. this.sides would give you more flexibility and precision.  

So in the object literal case, 'this' is the owner of the function - i.e. the object where the method is called.  

Also in the console. you could update the dice.sides value if you wanted. So `dice.sides = 10; dice.roll(); // would return a random number between 1-10.  

Another example: 

	var contact = {
		firstName: 'Andrew',
		lastName: 'Chalkley',
		fullName: function printFullName() {
			return this.firstName + " " + this.lastName;
		}
	}
	
#### Altering the state of our objects

This could be the beginnings of a calculator: 

	var calculator = {
		sum: 0,
		add: function(value) {
			this.sum += value;
    	},
    	clear: function() {
			this.sum = 0;
    	}, 
    	equals: function() {
			return this.sum;
    	}
	}

Then in the console you could run: 

calculator.add(3);
calculator.add(2);
calculator.equals(); // 5
calculator.clear();
calculator.equals(); // 0