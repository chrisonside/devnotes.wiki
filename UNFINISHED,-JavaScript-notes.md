
document.getElementById('right').innerHTML = 'blah';

document.getElementById(‘demo’).style.fontSize = “25px”;

document.getElementById(‘blah’).style.display=“none”;


console.log(‘blah’);
document.write(‘blah’); - Don’t use this!!
window.alert(‘blah’);
innerHTML(‘blah’);

Fixed values = literals
Variable values = variables

javaScript - camel case preferred

javaScript uses the Unicode character set

javaScript ignores white spaces


<button onclick=“document.getElementById(‘myImage’).src=‘ pic.bulbon.gif’”>Turn on the light</button>

what instanceof Object;

typeof(sum);
"number"



var newNode = document.createElement('p');
var textNode = document.createTextNode('I can display ' + carName);
newNode.appendChild(textNode);
document.getElementById('demo').appendChild(newNode);

var pos = str.lastIndexOf("locate");


You can either use the array literal method to create an array: 
var cars = [‘saab’, ‘merc’, ‘bmw’];

Or use the Keyword new…
var cars = new Array(’saab’, ‘volvo’, ‘bmws’);

Both are exactly the same, but for execution speed and simplicity, just use the array literal method. 



function myFunction() {
var age, 
voteable;

age = document.getElementById('age').value;
voteable = (age < 18) ? 'Too young':'Old enough';

document.getElementById('demo').innerHTML = voteable + ' to vote.';
}


In a web page, global variables belong to the window object.
Global variables can be used (and changed) by all scripts in the page (and in the window).


x = document.getElementById("numb").value;

var x = document.forms["myForm"]["fname"].value;
