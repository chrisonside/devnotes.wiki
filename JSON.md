#JSON

JavaScript Object Notation

JSON is a syntax for storing and exchanging data

It's a lightweight data-interchange format. 

##JSON is language independent

`Whilst JSON uses JavaScript syntax, the JSON format is text only, just like XML. Text can be read and used as a data format by any programming language`. 

JSON is self-describing and easy to understand.

JSON is an easier to use alternative to XML.

This JSON devines an `employees object`, with `an array of 3 employee records`. 

	{"employees":[
		{"firstname":"Peter", "lastName":"Smith"},
		{"firstname":"Paul", "Jones"}
	]}

##JSON.parse(text)

The JSON format is syntactically identical to the code for creating JavaScript objects. 

`Because of this similarity, instead of using a parser (like XML does), a JavaScript program can use standard JavaScript functions to convert JSON data into native JavaScript objects.`

So using JSON is particularly helpful (over using XML) when it comes to AJAX applications. You simply fetch a JSON string, andy then JSON.parse the JSON string. 

e.g. 

	var text = '{ "employees" : [' +
	'{ "firstName":"John" , "lastName":"Doe" },' +
	'{ "firstName":"Anna" , "lastName":"Smith" },' +
	'{ "firstName":"Peter" , "lastName":"Jones" } ]}';
	
	var obj = JSON.parse(text);
	
	// Use the new JavaScript object in your page:
	
	document.getElementById("demo").innerHTML =
	obj.employees[1].firstName + " " + obj.employees[1].lastName; 
	
	
**So the JavaScript function JSON.parse(text) can be used to convert a JSON text into a JavaScript object:**

N.b. 

Older browsers without the support for the JavaScript function JSON.parse() can use the eval() function to convert a JSON text into a JavaScript object:
	
	var obj = eval ("(" + text + ")");

`Native JSON support is included in all major browsers and in the latest ECMAScript (JavaScript) standard:`


##JSON Syntax Rules
Derived from JavaScript Object Notation syntax

 * Data is in name(in double quotes)/value pairs
 * Data is separated by commas
 * Curly braces hold objects
 * Square brackets hold arrays
 
 
####JSON values can be:  
 * A number
 * A string
 * A boolean
 * An array (in square brackets)
 * An object
 * null

###Compare it to JavaScript
As JSON syntax is derived from JavaScript Object Notation, very little software is needed to work with JSON within JavaScript.

For instance a JavaScript array of objects looks like: 

	var employees = [
    {"firstName":"John", "lastName":"Doe"},
    {"firstName":"Anna", "lastName":"Smith"},
    {"firstName":"Peter","lastName": "Jones"}
	];

And you can access the first entry like this: 

	employees[0].firstName + " " + employees[0].lastName;

Or this: 

	employees[0]["firstName"] + " " + employees[0]["lastName"]; 