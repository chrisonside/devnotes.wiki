#Objects

This stuff is taken from this article <http://javascriptissexy.com/javascript-objects-in-detail/>

Primitive Data Types
In JavaScript, there are currently (via MDN January 2016) 6 simple/primitive data types - numbers, strings, booleans, undefined, null and symbol (new in ECMAScript 6).

Primitive data types have a fixed size in the memory - according to <http://docstore.mik.ua/orelly/webprog/jscript/ch04_04.htm> (which might be out of date now), the number type is the largest of the primitive data types, occupying 8 bytes of memory. 

Complex/Reference data types
Objects, arrays and functions (arrays and functions are also objects).
They don't have a fixed size in the memory, and as they can't therefore be stored directly in the 8 bytes of memory associated with each variable, instead the variable stores a reference to the value (typically some for of pointer or memory address, so not the data value itself, but telling the variable where to look to find the value)

A great example of this in action is: 

	var a = 3.14;  // Declare and initialize a variable
	var b = a;     // Copy the variable's value to a new variable
	a = 4;         // Modify the value of the original variable
	alert(b)       // Displays 3.14; the copy has not changed

	// Now consider what happens if we change the code slightly so that it uses arrays (a reference type) instead of numbers:

	var a = [1,2,3];  // Initialize a variable to refer to an array
	var b = a;        // Copy that reference into a new variable
	a[0] = 99;        // Modify the array using the original reference
	alert(b);         // Display the changed array [99,2,3] using the new reference


Primitive Data types = immutable
Reference Data types = mutable (can be changed)

An Object is an unordered list of properties - which can be both primitive data types and reference data types. 

This allows you to build complex data structures.

Object Properties are identified using key values (unlike arrays, which just contains values, referenced by their index)

Object data properties have attributes (the following three are set to true by default):
- Configurable attribute
- Enumerable attribute
- Writable attribute

ECMAScript5 also specifies accessor properties which are getter and setter functions. 

Objects have inherited properties and own properties. 

- The own properties are properties that were defined on the object
- while the inherited properties were inherited from the object’s Prototype object.

Creating objects

If you are creating a simple object that will only be used once in your application to store data, these two methods suffice: 

1. Object literals - easiest and most common
2. Object constructor - the constructor simply being a function to initialise new objects, and the use of the new keyword to call the constructor

However, if you're going to be creating loads of objects, in the interests of DRY, you're better following a `Pattern for creating Objects`

1. Constructor Pattern (for creating Objects)

<http://codepen.io/chrisonside/pen/JGyNZe?editors=001>

This pattern encapsulates all the functionalites and properties of all the fruits (or cars in my example), by making just the `single Fruit function with inheritance`.

As per the codepen, inherited properties are defined on the object's prototype property, whereas an own property is defined directly on the object itself.

2. Prototype Pattern (for creating Objects)

<http://codepen.io/chrisonside/pen/BjwLpV?editors=001>

Accessing properties on an Object

1. Dot notation
2. Bracket notation

The in operator
You can use this to see if a property exists on an object (though it doesn't differentiate between own and inherited properties)

	console.log('regPlate' in porsche);

hasOwnProperty
Use this to see if an object has a property that is its own property: 

	console.log(porsche.hasOwnProperty('regPlate'));
	// Will print false if it's an inherited property.
	
Deleting properties of an object
You can't delete properties on an object that were inherited
If you want to delete properties that are inherited, you have to delete the inherited properties on the prototype object (i.e. where the properties were defined)
You can't delete properties with their attributes set to configurable
Read more on deleting properties here <http://javascriptissexy.com/javascript-objects-in-detail/>

Transferring objects via http
- You need to convert the object to a string, i.e. serialise the object - you can use the `JSON.stringify` function to serialize your objects (the JSON.stringify function is now standardized in ECMAScript 5).

- To deserialise your object (convert it from a string to an object again) you use the JSON.parse function. 

	

Critical - a function's prototype property and an object's prototype attribute

- `Every JavaScript function has a prototype property (the prototype property is empty by default)
- The prototype property's purpose is primarily inheritance - you `attach properties and methods on this prototype property when you want to implement inheritance` - i.e. when you want to make those methods and properties available to instances of that function.
- The prototype property is not enumerable - ie. isn't accessible in a for/in loop
- But Firefox/Safari/Chrome have a _proto_"pseudo" property that allows you to access an object's prototype property

Example of a simple inheritance with the prototype property: 
<http://codepen.io/chrisonside/pen/JGrbJL?editors=001>

As well as the `prototype property` of a  function, we should also consider the `prototype attribute` of the object being created - normally referred to as the `prototype object`:

- Created objects have 3 attributes, prototype, class and extensible attributes.
- An object's prototype attribute points to the object's parent - the object it inherited its properties from.
- The prototype attribute is set automatically when you create a new object.
- All objects that inherit from another object also inherit a constructor property, that points to the constructor of the object. 

	console.log(newObject.constructor);
	// Will display the newObject object's constructor
	
Note:
* The prototype.attribute of all objects created with an object literal or with the Object constructor (var blah = new Object()), equals the Object.prototype. 
* Object.prototype itself does not inherit any methods or properties from any other object.
	
		When we say the Object constructor method, this means: 
		var person = new Object(); 
		Which is the same as using an object literal:
		var person = {};
		 

* On the other hand, the prototype.attribute of objects created with a combo of the new keyword and a constructor function (other than the object() constructor mentioned above), get their prototype.attribute from the constructor function. 

	function Account() {
	
	}
	
	var userAccount = new Account();
	// This object is initialised with the Account() constructor, and so it's prototype attribute = Account.prototype.
	
	// This works in the same way as: 
	var array = new Array(); 
	// where array gets its prototype from Array.prototype (and inherits all of Array.prototype's properties, whether they be properties or methods)
	
Note that with ECMAScript5, you can create objects with `Object.create()`, which allows you to manually set the new object's prototype object. 

Why is prototype important? And when is it used? 

1. `Inheritance` (objects inserting properties and methods from other objects) - JavaScript does not have classical inheritance based on classes (as most other OO languages do), and therefore `all inheritance in JavaScript is made possible through the prototype property`.
2. So the JS Runtime can access properties on Objects (via their 'prototype attribute')
 - This relates to the `prototype chain`: if in your code you want to access a property of an object, JavaScript will start its search for that property directly on the object. If it can't find it there, it looks at the object's prototype attribute to see which object it is inheriting from so that it can go and search there next - this continues until there is no more prototype to follow. 
 - `This is the prototype chain - the chain from an object's prototype to it's prototype's prototype and onwards`.
 - If a property doesn't exist on any of the object's prototypes in its prototype chain, then the property does not exist and undefined is returned.
 - So to summarise this second use of prototypes, its how JavaScript accesses object properties and methods via the prototype object/attribute.