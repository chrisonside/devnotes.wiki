#Arrow functions

Arrow functions have shorter syntax than a function expression

Arrow functions don't require parentheses when your function only takes a single parameter. 

You can omit the curly braces when you're simply returning the result of your expression. 

 

	'use strict';

	var Person = function(data) {
    
    	for(var key in data) {
       	this[key] = data[key];
    	}
    
    	this.objectkeys = function(){
        	return Object.keys(this);
    	}

	}

	var chris = new Person({
		name: 'chris', 
    	job: 'IT'
	});

	console.log(chris.objectkeys()); //  'this' refers to chris

	var newkeys = chris.objectkeys;
	console.log(newkeys()); // 'this' refers to the node process and so will throw an error


####To fix this

Just add a arrow function in there instead of an annonymous function

	this.objectkeys = () => {
		return Object.keys(this);
	}

This arrow/lambda function binds the function to the instance of the person, whereever it is called. So: 

	console.log(newkeys()); // 'this' now refers to Chris  
	
	
#Promises

>With promises (ES2015), callback functions are handed off to another scope to be called once an event is complete. But you have to take extra care when handing off a callback function so that it still has a way to access its original scope. 

You can use `arrow functions` within promises, and the arrow function syntax makes the promise much easier to read. 

	this.greet = () => {
		this.teacher
	}

 