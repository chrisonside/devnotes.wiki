# Const & Let

The old school way, var, can occasionally cause unexpected behaviour. It's better to use the new ES6 keywords const and let

In fact, the use of var is no longer considered good practice, since there are number of scoping issues associated with var keyword. 

So just use const as your default, changing to let as and when you need to reassign variables. 

#### Const and let - block level scope

Both const and let have BLOCK LEVEL SCOPE. 

A block of code is anything between curly braces

This means that variables declared via let or const are not available outside of the block in which they are declared.

#### Issues with var

A classic issue that happens with the var keyword, is scoping issues where people leave the var keyword out of their function and reach out into the global environment to overwrite a variable value. 
	
	var name = 'Chris';
	function pretendFunction() {
		name = 'Pete';
		console.log(name); 
	}
	pretendFunction();
	
These issues can be hard to spot, but using const helps you spot the mistake - as any inadvertent reaching outside of a function to change a const variable value will result in a console error.

##### const

short for constant - use when the value of the variable will not change

**const should be your first choice for variables**, unless the variable needs to change for some reason (e.g. the score in a game, which needs to update)

const helps you protect your variable value from being overwritten by any stray assignments in your code

Once you create a const, you can't overwrite it with another value

	const num = 1;
	// Then in console if you try and assign a new value
	num = 2;
	// Uncaught TypeError: Assignment to constant variable()
	
You cannot reassign any value of a const variable, whether it's a:

* a number
* a string
* a boolean
* objects
* arrays

However - objects and arrays have methods and properties that MODIFY the object or array. And that **modification work for const arrays and objects** too. E.g. for an array:

	const days = ["Monday"];
	days.push("Tuesday");
	// console says 2 - i.e. no error
	days // console output would be ["Monday", "Tuesday"]
	
And for an object:

	const person = { name : "Chris" };
	person.last_name = "Smith";
	person
	// This would work fine - console output would be an Object with the new property included
	
	// BUT if you tried this, it would error
	const person = { name : "Chris" };
	person = {name: "Stan"}
	// Uncaught TypeError: Assignment to constant variable()
	
	// This would work fine 
	const person = { name : "Chris" };
	person.name = 'Stan';
	
So const doesn't prevent complex objects like arrays and objects from being modified - const just prevents them from being overwritten completely.
	
#### let

Use this when you'll want to reassign a variable

	let score = 0;
	score += 1;
	// Console will say 1
	
let works like var, allowing you to reassign variables. However, unlike var, let has block level scope

The let keyword is especially useful in FOR LOOPS (where var has traditionally produced unexpected behaviour when used to define the counter in a for loop)

	<button>Button 0</button>
	<button>Button 1</button>
	<button>Button 2</button>
	<script>
		const buttons = document.getElementsByTagName('button');
		
		for(let i = 0; i < buttons.length; i++) {
			const button = buttons[i];
			button.addEventListener('click', function(){
				alert('Button ' + i + ' has been pressed.' );
			});
		}
	</script>
	
The above works really well as the variable declaration of i is localised to each cycle of the for loop, meaning that the alerts will say the correct value of i. However if you had for(var i = 0....) then the alerts would just say the latest value of i //3 whenever any button was clicked. 

The let keyword is also very useful when it comes to adding strings together