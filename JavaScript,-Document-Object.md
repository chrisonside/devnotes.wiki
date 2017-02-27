These notes are based on the article <https://www.smashingmagazine.com/2014/05/mystery-jquery-object-syntax-basic-introduction/>.

The document variable is set automatically by the browser. It refers to the top of the document object model (DOM). The DOM is the browser’s own analysis of all of the HTML in the page, upon which the functionality of jQuery is built. For example, jQuery’s $("div") does roughly the same thing as document.getElementsByTagName("div").

The . that comes after $(document) signifies a wealth of functionality. The dot is used with JavaScript objects. At its simplest, a JavaScript object is a collection of properties. These can be variables E.g.  

	var digger = new Object();
	digger.species = "gerbil";
	digger.name = "Digger";
	digger.color = "white";

The variable digger is an object with three subvariables (also known as member variables)

Or we can also assign an object methods (also known as member functions): 
digger.speak = meepMeep;

(you'd have a function elsewhere called meepMeep - e.g. 

	function meepMeep() {
		alert('Meep Meep');
	}

Then if you wanted digger to speak, it'd be digger.speak();

If he learned english, you'd create another member function: 

	digger.sayMyName = myNameIs;

Then you'd have a function somewhere: 

	function myNameIs() {
		alert('Meep! I am a ' + this.species);
	}

N.b. `the special variable/keyword this is used in a function attached to an object, and refers to the containing object`. We call this method with the object (digger.sayMyName = myNameIs) - if we just called the function without the object, the special variable this would refer to the Window object, and so this.species would come back as undefined.

Then to call that member function, it'd be: 

	digger.sayMyName();

Objects can also be used as return values for functions. 

	function giveMeTheGerbil() {
	
	return digger;
	
	}
	
This would return a `reference` to the object digger, which we can then treat in exactly the same way as the original digger. 

	var digger2 = giveMeTheGerbil();
	digger2.sayMyName();

`However, you can just strip the intermediary variable (digger2), and just call sayMyName directly on the returned value of giveMeTheGerbil:`

	giveMeTheGerbil().sayMyName();

`And this is the same programmtic structure as in the first line of our jQuery example`

	$(document).ready(...);

If you are using jQuery, you can get the size of the window or the document using jQuery methods:

$(window).height();   // returns height of browser viewport
$(document).height(); // returns height of HTML document
$(window).width();   // returns width of browser viewport
$(document).width(); // returns width of HTML document