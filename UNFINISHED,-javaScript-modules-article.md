https://medium.freecodecamp.org/javascript-modules-a-beginner-s-guide-783f7d7a5fcc

#Modules
* clusters of related code
* highly self-contained
* distinct functionality
* can be shuffled, removed, added, without disrupting the system as a whole

###Why use modules
* Maintainability
* Namespacing (creating private space for our module's variables)
* Reusability

###Ways to incorporate modules

1.  Module pattern

The module pattern was used to mimic the concept of classes (which JavaScript didn't natively support before)

The idea being that we can store  private and public methods and variables inside a single object/module

That allows us to create a public facing API for the methods we want to expose... 

...Whilst still encapsulating private variables and methods in a closure scope 

(i.e. it's own evaluation environment, allowing us to hide variables and methods from the global/parent namespace)

Note that you can still access global variables from within the closure. 

**There are various ways to accomplish the module pattern**

>These approaches all have one thing in common: the use of a single global variable to wrap its code in a function, thereby creating a private namespace for itself using a closure scope. (e.g. in the example below, var checkFinances is the single global variable).

* Anonymous closure
* Global import (approach used by libraries like jQuery)
* Object interface
* Or the Revealing Module Pattern (which we've used quite a bit)

###The RVP (revealing module pattern)

* Ensures all methods and variables are kept private until explicitly exposed

		var checkFinances = (function() {
	
			var yearlyIncome = 1200000;
			var yearlyOutgoings = 500000;
	
			var incomings = function() {
				var monthlyIncome = yearlyIncome / 12;
				return 'Monthly income is ' + monthlyIncome; 
			};
	
			var outgoings = function() {
				var monthlyOutgoings = yearlyOutgoings / 12;
				return 'Monthly outgoings are ' + monthlyOutgoings;
			};
	
			// Exposed to the rest of the programme
			return {
				incomings: incomings,
				outgoings: outgoings
			}
	
		})();

		// Then to call those exposed methods
		checkFinances.incomings();
		// 'Monthly income is 100000'


##Disadvantages of module pattern

As a dev, you need to know the right dependency order to load your files in.

You still need to be careful about namespace clashes - if two of your modules have the same name, there's trouble. Also you might have two versions of a module, and need both, what then? 

>So people looked for a way to ask for a module's interface without going through the global scope.

2 popular approaches are:
* CommonJS
* AMD

###CommonJS

>CommonJS are a volunteer working group that designs and implements JavaScript APIs for declaring modules

A CommonJS module is:
* A reusable piece of JavaScript which exports specific objects
* And which makes those objects available for other modules to require in their programs

So with CommonJS, you'd have:
* Various JavaScript files
* Each javaScript file stores modules in its `own unique module context` (just like wrapping it in a closure, as with the module pattern)
* Within this scope/unique module context, we use the `module.exports object` to expose modules
* And we can use `require` to import modules from other CommonJS modules

#####Advantages of CommonJS over module pattern

1. Avoiding global namespace pollution
2. Making our dependencies explicit
3. The syntax is very compact

		// In personTalk.js 
		function personTalk() {
		
			this.sayHi = function() {
				return 'hello';
			}
			this.sayBye - function() {
				return 'bye';
			}
		}
		
		module.exports = personTalk;

		// Then in human.js
		var personTalk = require('personTalk');
		var personTalkInstance = new personTalk();
		personTalkInstance.sayHi(); // 'hello'
		
