Object literals aren't the only way to create objects. They are great for one off objects or passing values to a function. 

If you're making a lot of similar objects, you can use a constructor function to generate new objects of the same kind. 

A construtor function:

* Describes how an object should be created
* Creates similar objects
* Each object created is known as an instance of that object type

		function Contact(name, email){
			// this = {}
			this.name = name;
			this.email = email;
			this.sendEmail = function(){ /* Do something */ }
			
			// it's optional in constructor functions to have a return, e.g. return this;
		}
		
		var contact = new Contact('Chris', 'chris@hotmail.com');
		var contact2 = new Contact('Dave', 'dave@live.co.uk');
		
The `new` keyword turns a regular function call into a constructor function, which does a couple of things:

1. this inside of the constructor function means a new instance of an object (as demonstrated by the // this = {} note above)
2. So when you use new, it alters what this is in the function - a new object - where you can assign properties or methods

Remember you don't tend to see `return this;` at the end of the Constructor function, as it's not required.  

People capitalise the constructor function name as a convention, so that you know as a dev when to use the new keyword. 

You could use constructor functions for:

Playlist objects on something like Spotify

In a to do list app, you could have task objects

In an adventure game you could have player objects, monster objects, level objects etc.

In a social app you'd have friend objects, favourite objects etc. 

Constructor functions help keep your programming DRY and your code organised. 

## Dice constructor: 

	function Dice(sides) {
		this.sides = sides;
		this.rollDice = function(){
			var randomNum = Math.floor(Math.random() * this.sides) + 1;
		   	return randomNum;
		}
	}

	var dice6 = new Dice(6);
	var dice10 = new Dice(10);

	console.log(dice6.rollDice === dice10.rollDice); // FALSE

The reason it is false (and why the dice6.rollDice method is not the same as the dice10.rollDice method), despite them doing the same thing and us having only written the method once, is that: 

* `every time the new Dice constructor is called, we're running the code in the constructor block again and again
* So every time we run the new Dice constructor, we're assigning sides to the newly created sides property
* And we're assigning a new property rollDice again, with an anonymous function. 

This means that our programme is taking up more space in the computers RAM or memory, which can cause your app or the whole browser itself to slow down. Whilst modern computers can handle this, it would be an issue in older computers, or if you wanted to embed your application in electronics for instance, where there is very little RAM/memory available. 

So what are the options...

Well one (bad!) option would be to extract the anonymous function out of your constructor, and just reference it from your constructor, so that the anonymous function isn't bundled up every time in a constructor call. 

e.g. 

	function diceRoll(){
		var randomNum = Math.floor(Math.random() * this.sides) + 1;
			return randomNum;
	}

	function Dice(sides) {
		this.sides = sides;
		this.rollDice = diceRoll;
	}

However, this isn't great, as you'd end up with cluttered code, as you'd get lots of random functions not connected to any constructor functions, floating around in your code. In a larger app this could make the code hard to organise. 

## Prototype property

JavaScript provides a way to organise our code with constructor functions, using the special property Prototype. 

The prototype property allows you to add properties and methods to objects with the same constructor function.

The prototype on a constructor function, is an object like an object literal. 

	Dice.prototype

And the prototype object can be added to: 

	function Dice(sides) {
		this.sides = sides;
	}

	Dice.prototype.roll = function() {
	var randomNum = Math.floor(Math.random() * this.sides) + 1;
		return randomNum;
	}
	
// Note that the prototype isn't needed WITHIN the constructor function... How does this work? 

`JavaScript is known as a prototypal programming language, meaning you can use prototypes as templates for objects, for values and behaviour to be shared between instances of objects.`

So instead of the roll method being defined for every instance when we construct an object, it is shared between all instances via the prototype/template.

So: 

	function Dice(sides) {
		this.sides = sides;
	}

	Dice.prototype.roll = function(){
		var randomNum = Math.floor(Math.random() * this.sides) + 1;
		return randomNum;
	};

	var dice = new Dice(6);

So what happens when we call dice.roll now? 

1. the JavaScript interpreter tries to call roll on the Object itself (so on the `var dice` which we created via the new keyword) 
2. If it's not there, the JS interpreter checks it's prototype. If the JS interpreter finds roll there, it will call the roll method in the context of that instance. 

If you now ran that code again: 

	console.log(dice.roll === dice10.roll); 
	
It would log TRUE

This is because they are the same reference, that is the roll method on the prototype rather than new roll methods on each instance. 

Another e.g. 

	function Monster(name) {
		this.name = name;
		this.health = 100;
	}
	
	Monster.prototype.takeDamage = function() {
		this.health--;
	};

## Inheritance

`What happens when there are objects with similar properties and behaviour?` - it's not efficient to create separate constructor functions for each object, especially if the objects share the same behaviour. 

This is where inheritance comes in - a programming technique that let's you share the same code between similar types. 

E.g. if we had a playlist app that worked with song objects, and you also wanted to have movie objects... 

Both songs and movies would have titles, durations, isPlaying property, plus similar behaviours like play() and stop(). Differences could be that the song has an artist and the movie has a year or cast for example. 

For all this common code we could create a Media type that featured all the common properties and behaviours. And we could link it to the other types of media (song and movie) - this linking is called `creating a prototype chain`.

Order the javaScript interpreter follows when you access a property or method on an object:
1). checks if it's directly on the instance
2). if not, check the prototype
3). if not, check the next prototype up the chain

This shows how powerful javaScript's OO approach to programming. `Prototypes let you encapsulate code and share the code with related objects really easily`.

##### call() method

In javaScript you can call any function programatically using the call() method. Functions (just like strings and arrays) are objects themselves and have properties (e.g. prototype) and methods (like call()).

Call() allows us to execute a function, but where we can specify what the function should use as `this`.

##### Creating inheritance in javaScript example

	function Media(title, duration) {
		this.title = title;
		this.duration = duration;
		this.isPlaying = false;
	}
	
	Media.prototype.play = function() {
		this.isPlaying = true;
	}
	
	// And then we want the song to inherit the properties and methods of the Media constructor
	
	function Song(title, artist, duration) {
		// The song variable is a new instance of the song, when we called the Song constructor
		var song = this;
		// As we aren't using the new keyword, Media.call() is acting like a regular function, and all it's doing is decorating the song with new properties
		Media.call(song, title, duration);
		// It's actually more common to just use this in the call function (rather than setting it to song for ease of reading like above)
		// e.g. Media.call(this, title, duration);
		this.artist = artist;
	}
	
	// Now set up prototype chain
	Song.prototype = Object.create(Media.prototype);
	// Copies references to the Media's prototype properties and methods to the Songs prototype
	
	// If we wanted we could now add specific methods to the prototype for the Song
	Song.prototype.toHTML = function() {
		... code goes here
	}
	