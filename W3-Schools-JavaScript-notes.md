
JAVASCRIPT BASICS

A scripting language is a lightweight programming language. 

Javascript is a scripting language - a lightweight programming code that can be inserted into HTML pages. 

Javascripts can be put in the <body> or <head> section of an HTML page, or in an external .js file. Common to put them in one place. You can have unlimited script tags. 

If you are linking to an external .js script: 
<script src="myScript.js"></script>
n.b. External scripts cannot contain <script> tags

You just need to put it in <script> tags. Old examples may have script tags which say type="text/javascript", however you don't need this as JavaScript is the default scripting language in all modern browsers and in HTML5. 

Javascript statements are "commands" to the browser - telling the browser what to do. e.g. the JavaScript statement tells the browser to write "hello" inside an HTML element with id="hi".

Javascript commands, browser does the grunt work. 

Use a semi-colon at the end of each executable statement. 

JavaScript code (or just JavaScript) is a sequence of JavaScript statements - each statement is executed by the browser in the sequence they are written. 

White space is ignored by Javascript. So it doesn't matter if you have spaces either side of a = sign for instance. e.g. var person="bill"

If you want to break up a code line within a text string you use a backslash:
e.g. document.write("Hello \
world!:);

Commenting something out (// or /* for a block) can be useful for debugging - comment out one line at a time for instance. 


Things you can do with JavaScript: 

Reacting to events
<button type="button" onclick="alert('Welcome')">Click me!</button>
The alert() function isn't used much in JavaScript, but it's handy for trying out code. 

Changing HTML content
variable_x  =  document.getElementById("demo") // Find the element with the id demo
variable_x.innerHTML="Change content to this!"; // Change the content

n.b. document.getElementById("some id") is defined in the HTML DOM - the official W3C standard for accessing HTML elements. 

Changing HTML attributes, src in this case, where we're changing images. 
You can change the source attribute of an HTML image. 

<!DOCTYPE html>
<html>
<body>
<script>
function changeImage() {
element_variable = document.getElementById('myimage');
if (element_variable.src.match('bulbon') // Check if the source attribute has a match for bulboff
{
element_variable.src="pic_bulboff.gif";
}
else {
element_variable.src = "pic_bulbon.gif";
}
} // Ends function changeImage()
</script>

<img id="myimage" src="pic_bulboff.gif" onclick="changeImage()" width="100" height="180">
</body>
</html>

Changing HTML styles - change the style of an HTML element, rather than an attribute
// Find the element - var_target = document.getElementByID("target");
// Then change the style var_target.style.color="#ffffff";

Validate input
var_number = document.getElementByID("number");
if isNaN(var_number) { // if the number is not a number
alert("Not numeric")
};

Writing into HTML output (you can only use document.write in the HTML output): 
<script>document.write("<h1>This is a heading</h1>");
document.write("<p>Add in this paragraph</p>");
</script>
With document write you aren't waiting for an event to happen - it just gets written in from the start. Not sure how helpful this functionality is. 
**** You can't use document.write after the document has loaded (e.g. via an onclick event, or the whole document will be overwritten. e.g. if you had a function inside your script tag which carried out the document.write, which you called via an event like onclick. 



JAVASCRIPT FUNCTIONS AND EVENTS

Usually, you want to execute code when an event occurs. Like when a user clicks a button. 
So you put Javascript code inside a reusable function. And call that function when an event occurs. 

<head>
<script>
function clicked() {
   document.getElementById("change_this").innerHTML="Says this now";
}
</script>
</head>

<body>
<p id="change_this">A paragraph</p>
<button type="button" onclick="clicked()">Push it</button>
</body>


Javascript code blocks (e.g. functions)
You often group JavaScript statements together in a block - for example in JavaScript functions. 




VARIABLES

It's good programming practice to declare all the variables you'll need in one place at the start of your code.
Single or double quotes are just fine when assigning values. 
You declare variables in Javascript using the var keyword.
e.g. 
<p id="carmake"></p>
var carmake = "volvo";
document.getElementById("carmake").innerHTML="carmake";

You can declare many variables in one go if you like: 
var car = "volvo", price="30", town="harrow"; (you can do a line break after each , if you want cleaner looking code). 

You can just declare the variable to start with if you like, minus the value e.g. var carmaker;
Variables declared without a value will have the value undefined. 
Undefined values for variables are common where you want the value to be something that is calculated, or something that will be provided later on. 
N.b. if you redeclare a variable, it won't lose it's value (unless you overwrite it). 
So:
var carname = "volvo";
var carname;
(it would still have the value "volvo")

N.B. to actually empty a variable you'd need to assign it a value of null:
var carname = null;

You can also do arithmetic with variables: 
var num = 2;
var final = num + 4;

Local variables
- A variable declared (e.g. var example) within a JavaScript function becomes local and can only be accessed from within that function (the variable has local scope). 
- So you can have local variables with the same name in different functions
- Local variables are deleted as soon as the function is completed. 
- Variables declared outside a function become Global (meaning all scripts and functions on the web page can access it)
- Lifetime of JavaScript variables: 
Begins when they are declared
Local variables are deleted when the function is completed
Global variables are deleted when you close the web page

n.b. you declare a variable by: var example = ….. If however you assign a value to a variable that has not yet been declared, the variable automatically is declared as a global variable, even if it's executed inside a function. e.g. carname = "volvo"; 

DATA TYPES

JavaScript has dynamic types - so the same variable can be used as different types: 
var x = "string" // x is a string here
var x; // now x is undefined
var x = 5 // now x is a number

If you have quotes within a string text, just make sure that the quote inside is different to those surrounding the string (i.e. use single quote mark if using double quotes around string. 

JavaScript booleans are often used in conditional testing. 

JavaScript Arrays:

var cars = newArray();
cars[0] = "Saab";
cars[1] = "Volvo";
cars[2] = "Merc";

OR

var cars = newArray("Saab", "Volvo", "Merc");  // This is a condensed array

OR

var cars = ("Saab", "Volvo", "Merc");   // literal array
 
If you want to (it's not essential at all), when you declare a new variable you can declare it's type too using the new keyword: var carnage = new String; var x = new Number;




JAVASCRIPT OBJECTS

An object is delimited by curly braces. 
Inside these braces the object's properties are defined as name and value pairs. 
The properties are separated by commas. 

e.g. person object
var person = {
firstname  : "John", 
lastname: "Doe", 
age: "39"
};

Then to address object properties, you can do it in two ways:
var name = person.lastname;
var name = person["lastname"];

ALMOST EVERYTHING IN JAVASCRIPT CAN BE AN OBJECT:
- JavaScript variables are all objects. When you declare a variable you create a new object. 
- Strings, numbers, arrays, dates etc can be objects
- You can also create your own objects
- Objects are data, with properties and methods. 

e.g. in this example we'll create an object called car, and add two properties to it….
It has properties:
car.name = Fiat
car.model = 500
And it has methods:
car.start()
car.drive()

All cars have these properties, but the values differ from car to car
All cars have these methods, but they are performed at different times. 

There are several ways to create new JavaScript objects, and you can also add properties and methods to existing objects. 

Accessing object properties: 
objectname.propertyName

e.g. use the length property of the String object to find the length of a string: 
var message = "hello";
var x = message.length;
(the value of x after execution of the code is 5).

Accessing object methods:
objectname.methodName()

e.g. this example uses the toUpperCase() method of the String object, to covert a text to uppercase. 
var name = "Chris";
var upper = name.toUpperCase();
(the value of upper after execution of the code will be "CHRIS")



JAVASCRIPT FUNCTIONS

- A function is written as a code block inside curly braces
- Preceded by the function keyword
- The code within the function will be executed when someone calls the function
- The function can be called directly when an event occurs (e.g. onclick), or it can be called from anywhere by other JavaScript code. 

- You can pass arguments or parameters to functions
- You can send as many as you like, separated by commas. 
- You declare the arguments as variables in the function (e.g. function myFunction(var1, var2){
alert('This guy var1 is a var2');
}
- Then pass in values from your code (e.g. <button onclick="my Function('Harry', 'wizard')">Try it</button>


Functions with a return value
- Sometimes you want your function to return a value back to where the call was made (the function call will be replaced with the return value)
- You use the return statement for this
- When using the return statement, the function stops executing as the specified value is returned. 

e.g. 
function multiplyNums(num1, num2) {
	return num1*num2;
}

document.getElementById("demo").innerHTML=multiplyNums(2,4);
(The innerHTML of the "demo" element will be 8 in this case)….

You can also use return just to simply exit a function: 
e.g. function mulitplyNums(a,b) {
	if(a>b){
		return;
	}
x=a+b;
}
// In this case, if a >b then you exit the function, and you won't calculate the sum of a + b. 


OPERATORS

I knew most of these already, just to recap on logical ones though:
- && and
- II or
- ! not
Logical operators are used to determine the logic between variables or values

JavaScript also contains a conditional operator that assigns a variable based on some condition: 
variablename=(condition)?value1:value2
e.g.
voteable = (age<18)?"Too young":"Old enough";

UP to conditions so far! 