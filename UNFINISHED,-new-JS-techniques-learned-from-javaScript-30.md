
	window.addEventListener('keydown', function(e) {
	console.log(e.keyCode);
	// Your code could go here...
	});
	// Or you could have done this which is cleaner and preferential i.e. don't overload the eventListener
	window.addEventListener('keydown', myFunction);


	document.querySelector('.classname') - find only one (the first one found)
	document.querySelectorAll('.classname') - find all of them

Attribute selectors using ES6 template strings (allows you to intersperse variables in a string)
	
	const audio = document.querySelector(`audio[data-key="${e.keyCode}"]`);

Or you could use a classname...
	
	const key = document.querySelector( `.key[data-key="${e.keyCode}"]`)
	
if(!audio) return; // stop the function running altogether

// Set the audio back to the start. currentTime is a HTML Dom property for audio/video elements
audio.currentTime = 0;
audio.play();

key.classList.add('playing');
key.classList.remove('playing');
key.classList.toggle('playing');
// equivalent of jquery's addClass etc. 

Rather than using setTimeOut function to do something once a CSS transition has ended e.g. 
setTimeout(function(){
	// Now do something	
}, 700)
The better thing to do (which means you don't have to worry about keeping js and css timings in sync) you can listen for a transition end event:

	const keys = document.querySelectorAll('.key');
	
	// Similar to jQuery, in javaScript you can't attach an event listener to a whole array of things. So you need to loop over them to attach an event. 
	
	// We'll make use of forEach() from ES3 and arrow functions from ES6
	// The forEach() method calls a provided function once for each element in an array, in order.
	keys.forEach(key => key.addEventListener('transitionend', removeTransition));
	
	// Then you'd also have a removeTransition function
	
	function removeTransition(e) {
		// In our example We only wanted to look out for the transform transition (it had transition all in CSS)
		if(e.propertyName !== 'transform') return; // Skip if it's not a transform
	}