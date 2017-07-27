
<https://scotch.io/bar-talk/4-javascript-design-patterns-you-should-know>

### Module Pattern

A very common pattern for keeping pieces of code encapsulated and independent of other components. A great way to structure your code. 

Along the lines of OO languages, modules can be seen as JavaScript 'classes'. With this pattern we get encapsulation, and a pattern that allows for public and private access levels. 

You create the private universe/scope via IIFE (immediately invoked function expresssions) - i.e. `a close that protects variables and methods`.

This closure returns an object, rather than a function. Code outside of our closure can't access the private variables as it's not in the same scope.

	(function(){

		// Private variables and functions are declared here
	
		return {
			// Your public variables and/or functions are declared here, and returned as part of the object
		}

	})();

Example of module pattern:

	var loginWithPassword = (function(){
	
		var password = '123456';
		
		var enterPassword = function() {
			var element = document.getElementById('password-box');
			element.innerHTML = password;
		}
		
		return {
			callEnterPassword : function() {
				enterPassword();
				console.log('password entered');
			}
		};
	
	})();


So callEnterPassword is bound to the returned object and can be referenced in the loginWithPassWord namespace. `If something is not bound to the returned object, you can't reference it`. 

Then if you run: 

	loginWithPassword.callEnterPassword(); // Runs enter password function and logs 'password entered'
	
	console.log( loginWithPassword.password ) // undefined


### Revealing Module Pattern

This is a variation on/descendant of the Module Pattern. 

There are at least 3 different ways to implement the Module Pattern, but the Revealing Module Pattern is the only descendent of the Module Pattern that has an official name.

The differences between the Revealing Module Pattern and the other variants of the Module Pattern is primarily in how public members are referenced.

Differences between the Module Pattern and the Revealing Module Pattern (plus notes on other variants) - <http://stackoverflow.com/questions/22906662/javascript-design-pattern-difference-between-module-pattern-and-revealing-modul>

`Purpose is to maintain encapsulation and reveal certain variables and methods returned in an object literal.`

	var showNums = (function(){

		var privateNum = 100;
	
		var privateMethod = function() {
			console.log('Inside a private function');
			privateNum++;
		}
	
		var methodToExpose = function() {
			console.log('Happy for this to get exposed');
		}
	
		var otherMethodToExpose = function() {
			privateMethod();
		}

		return {
			first: methodToExpose,
			second: otherMethodToExpose
		}

	}();

Now if you run:

	showNums.first(); 'Happy for this to get exposed'
	showNums.second(); 'Inside a private function'
	showNums.methodToExpose(); // Undefined
	
Note that despite being able to call showNums.first(), `showNums.methodToExpose` returns undefined i.e. you are unable to reference the private methods. A disadvantage of this is unit testing challenges, and the fact that public behaviours are non-overridable.

Addy Osmani on disadvantages of the RMP:
`A disadvantage of this pattern is that if a private function refers to a public function, that public function can't be overridden if a patch is necessary. This is because the private function will continue to refer to the private implementation and the pattern doesn't apply to public members, only to functions.

Public object members which refer to private variables are also subject to the no-patch rule notes above.

As a result of this, modules created with the Revealing Module pattern may be more fragile than those created with the original Module pattern, so care should be taken during usage.`

### Prototype design pattern

The Prototype design pattern relies on the JavaScript prototypal inheritance.

You mainly use the prototype model for creating objects in performance-intensive situations. We used it on the ad project for instance. 

The objects created are clones (shadow clones) of the original object, and these created objects are then passed around. 

Example use case of prototype design pattern given in <https://scotch.io/bar-talk/4-javascript-design-patterns-you-should-know> is if an object (that will be used in other parts of an app) is created on the back of an extensive database operation - if other processes in the app need to use this object, rather than repeat the extensive database operation, just clone the previously created object. 

`To clone an object, a constructor must exist to instantiate the first object`. Then by using the keyword `prototype`, variables and methods bind to the object's structure. 

Constructor example: 

	var tennisRacket = function() {
		this.material = 'graphite';
		this.manufacturer = 'wilson';
		this.strings = 100;
	}
	// Note the ; after the prototype variables
	
	tennisRacket.prototype.hit = function() {
		// Hit tennis ball
	}
	
	tennisRacket.prototype.deflect = function() {
		// Deflect ball
	}
	
So this constructor `allows the creation of a single tennisRacket object.`

If we `now create a new tennisRacket object, it will retain the states initialised in the constructor`. The methods hit and deflect are also maintained as we declared them with prototype. 

You can also extend functions on the prototype with different syntax if you want:

	var tennisRacket = function() {
		this.material = 'graphite';
		this.manufacturer = 'Wilson';
		this.strings = 100;
	}
	
	tennisRacket.prototype = {
		hit: function() {
			// Hit tennis ball
		},
		deflect: function() {
			// Deflect tennis ball
		}
	}
	
	// Looks like we are creating an object on the tennisRacket prototype, whose properties are functions. 
	
### Revealing Prototype Pattern

The Revealing Prototype Pattern returns an object literal, and so provides encapsulation with public and private members. 

So we can choose what we want to expose in the current prototype. 

	var footballFan = function() {
		this.legs = 2;
		this.country = 'england';
	}

	footballFan.prototype = function() {
	
		var cheer = function() {
			// Cheer
		};
	
		var shout = function() {
			// Shout
		};
	
		return {
			celebrateGoal: cheer,
			appealForCorner: shout
		}
	
	}();

`The functions cheer and shout are shielded from the returning object due to being outside of the returned object's scope`. 


	



