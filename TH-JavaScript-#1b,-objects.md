# OBJECTS - a key data structure

Huge subject - javaScript is often referred to as a Object Oriented / Object based programming language.

`Almost everything in javascript = functions, arrays, strings, numbers, & booleans for example, are either an object, or can be treated as an object.`

Simplest way to think of an object - something that has: 

* properties
* methods

### Properties  
Are like a variable that belongs to the object. 

### Methods  
Something the object can do, or that can be done to the object. 

For example, the array object has properties like [1,2,3].length, and the array object also has lots of methods as above, like push, shift etc. 

`One of the great things about objects (compared to arrays) is that you can use clear key names so that people know what the data values relate to`. 

#### You can also create your own objects

It's a big part of more advanced javaScript to create your own objects. 

#### Focus for now though is one particular use of objects - to store and access data

So far looked at two ways of storing data, variables and arrays. 

But `javaScript objects let you store data in property/value (or key/value) pairs`. Think of a key/property name like a variable name, and a value like the value of that variable.

`So think of an object as a single item that holds multiple variables`.

#### How to create an object

Start by assigning an `object literal` to a variable. 

	var student = { };
	
{ } - these represent an object. (don't get mixed up with the square brackets which represent an array).

For the key value pairs, the key acts like a variable, so the normal rules apply for naming them (can't start with numbers, don't need quotes round them etc): 

	var student = {
		name: "Dave"
	};

The value part can be any of the data types we've covered, so a string, boolean, integer, even an array. You can even put another object as a property of an object.

	var student = {
		name: "Dave",
		grades: [20,23,25,29]
	};

To make easy to read, put each new property value pair on a new line and indent them. And put a space after the colon. Pick a style and stick to it. 

	var person = {
		name: 'Sarah',
		age: 35,
		student: true,
		skills: ['JavaScript', 'HTML', 'CSS']
	};

`So javaScript objects let you store multiple pieces of information in a single variable - so in this way they are similar to arrays. However, arrays use a number (an index) to access an array items, whereas objects use a key to access their properties`. 

#### Two ways to access object properties

1). You can use the brackets method (less common):

	person['name'];  
	e.g. alert( person['name'] ); 

2). However a more common and easier way is 'dot notation':

	person.name  
	e.g. alert( person.name );

You `can also set/update a property's value this way`: 

	person = {
		name: 'Chris',
		age: 35
	}
	
	person.name = 'Bob';  
	(you could also have done person['name'] = 'Bob')
	
You can `also create new properties on the fly` this way: 

	person = {
		name: 'Chris',
		age: 35
	}
	
	person.country = 'England';
	// This line adds a country property to the object, but also assigns that property a value. 
	

One way to think of an object (like the person object - so an object used to store multiple properties and values) is like a kind of package for variables - think of properties as a collection of variables contained inside the object. 

`This helps keep related data grouped together in one easily accessible unit - therefore simplifying the handling of data - you can pass an object (and all of it's properties) as a single argument to a function for example (particularly helpful if you want to return a lot of information from a function - remember the return keyword in javaScript only lets you return one thing, but by returning an object full of information, you can create a function that returns one thing, but that's full of lots of information)`. 

JS Fiddle on `accessing and updating` properties: <http://jsfiddle.net/chrisonside/t385xcee/>

#### You can also access properties and methods of the values

For example person.skills.length and person.skills[0] - `since the value of skills in this object is an object itself (an array), we can access properties of that object too`. 

We can also access methods of values too, e.g. person.skills.join(', ')

	var person = {
		name: 'Sarah',
		age: 35,
		student: true,
		skills: ['JavaScript', 'HTML', 'CSS']
	};

	function print(message) {
		var div = document.getElementById('output');
    	div.innerHTML = message;
	}

	var message = '<p>Hello, my name is ' + person.name + '.</p>';
	message += '<p>I am ' + person.age + ' years old</p>';
	person.name = 'Jordan';
	message += '<p>But I wish my name was ' + person.name + '.</p>';
	message += '<p>I have ' + person.skills.length + ' programming skills, and my favourite is ' + person.skills[0] + '.</p>';
	message += '<p>My skills listed are' + person.skills.join(', ') + '.</p>';
	print(message);
	
## 'for in' - Looping through an object's properties

Because array values have a numeric index, a for loop provides an easy way to access each item in the array. 

`But for objects, you can access each property in an object using a special type of loop only available to objects - the for in loop, which loops through each property in an object.`

	var person = {
		name: 'Sarah',
		age: 35,
	};
	
	for ( var key in person ) {
		console.log(key);
	}
	// So far we are only accessing the key names, so this would output name & age
	
* So the format is `for ( var key in object ) { }`
* key is just a variable name, a bit like a placeholder in a function. So you can change this to anything you want. e.g. 
	
		for ( var propName in student ){
			console.log(propName);
		}

* for, var and in are keywords though - they can't be changed. The var keyword is optional though (MDN includes it in their documentation).

**`To actually access the values of the properties, you can only use bracket notation inside a for in loop, dot notation won't work` - if you tried in the following example to have person.propName, the javascript interpreter would literally look for a property called propName. So it has to be bracket notation. **

	var person = {
		name: 'Sarah',
		age: 35,
	};
	
	for ( var propName in person ) {
		console.log( person[propName] );
	}
	
If you wanted, you could console log the property names and their values: 

	var person = {
		name: 'chris',
		age: 35
	};
	
	for( prop in person ) {
		console.log( prop, ': ', person[prop] );
	}
	// Note that a cool feature of javascript console is that it lets you print out multiple strings, just be adding commas followed by the next string you want to print.  
	
	
## Mixing and matching arrays and objects

It's very common to combine the two by creating an array of objects. 

`Objects are great as the descriptive key names make it easy for anyone viewing the object to know what the data is`. So we could update our array from earlier to include objects inside the array: 

	var quizInfo = [
			['What is the capital of China?', 'beijing'],
    		['What is the capital of England?', 'london'],
    		['What is the capital of the USA?', 'washington'],
    		['What is the capital of France?', 'paris']
	];
	
Would become: 

	var quizInfo = [
		{
			question: 'What is the capital of China?',
			answer: 'beijing'
		},
		{
			question: 'What is the capital of England?',
			answer: 'london'
		},
		// and so on
	];

Now, whereas with the array when we were looping through the questions and wanted to access data, we'd have something along the lines of:

	question = quizInfo[i][0];
	answer = quizInfo[i][1];
	
Now (using the objects within an array approach), we can simplify this & and make the code more readable by getting rid of the second array notation, by adding a property name instead.

	question = quizInfo[i].question;
	answer = quizInfo[i].answer;
	
`So whilst multi dimensional arrays work fine, having objects within arrays just makes your code easier to read.`  

Note that if your objects don't have many properties, it's fine to put them on one line, if it makes it more readable: 

var quizInfo = [
		{ question: 'What is the capital of China?', answer: 'beijing'},
		{ question: 'What is the capital of England?', answer: 'london'},
	];
	
## So recap
	// array literal
	var array = [];

	// object literal
	var object = {};