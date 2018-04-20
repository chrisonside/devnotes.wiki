# Drills

### Check if something is an array. 3 different methods... 

	var chris = ['item1', 'item2'];

	if(chris instanceof Array) { console.log('array'); }
	
	Array.isArray(chris);
	
	if(chris.constructor == Array);
	
### Loop through array to add listeners

const keys = document.querySelectorAll('.key');
keys.forEach(key => key.addEventListener('transitionend', callbackFunction));

### Listen for keydown events

window.addEventListener('keydown', callbackFunction);

### Using template literal

const audio = document.querySelector(`audio[data-key="${e.keyCode}"]`);

### Set Interval 

To run a function every second for instance

setInterval(callbackFunction, 1000);

## Set a second hand on a clock

const secondHand = document.querySelector('.sec-hand');

function setClock() {
const now = new Date();

const seconds = Date.getSeconds();
secondsRotation = ((seconds / 60) * 360) + 90;
secondHand.style.transform = `rotate(${secondsRotation}deg)`;
}

setInterval(setClock, 1000);

