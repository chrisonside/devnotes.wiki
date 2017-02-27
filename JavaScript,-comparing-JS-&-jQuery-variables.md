#JavaScript & jQuery variables

It's convention to name your jQuery modules starting with a $ sign. 

This is because when you compare: 

	var a = document.getElementByID('test');
	
and

	var b = $('#test');

vars a & b are very different. 

The old school JavaScript method simply finds the node in the DOM. However, the jQuery way finds a jQuery object that contains the node, but also various other things as well.  