Understanding Closures in JavaScript - Treehouse

Often comes up in interviews

All about problem associated with the global scope in JavaScript.

Say you had this example:

var count = 0;

	function countDogs() {
		count += 1;
		console.log('there are ' + count + 'dogs')
	}

	function countCats() {
		count += 1;
		console.log('there are ' + count + 'dogs')
	}

This could be a disaster and is a serious bug, as they'd be sharing the same global variable.

To maintain separate states for our two counters, we could create two different variables, var dogCount and var catCounts. But if this was a big programme, you'd spend way too long coming up with bloated unique variations of variable names, unfeasible! Closures help solve these problems. 

#Closure

>A closure is a function with access to its own private store of variables, that no other function knows about or can access

You can create any number of closures, and all of them can have variables inside that have the same name - that's the beauty of closures, because their variables are hidden from all other functions. 

var birds = 3;

function dogHouse() {
	var dogs = 8;
	function showDogs() {
		console.log(dogs);
		console.log(birds);
	} 
	return showDogs;
}

If the inner function is returned and assigned to a variable: 

var getDogs = dogHouse

