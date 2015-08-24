50% vertical align doesn't work if parent has min-height in %, has to be height in %
absolute positioned divs don't respect padding of parent - unless you forget to position one of the axis (e.g. you forget left: 0;) - then it will respect that padding value. 

CSS animations don't work in IE9 - better to use jquery animate effects for more consistent browser support

Ed uses js- or id's to target html elements in his javaScript. 

CSS Animations and CSS Transitions don't work in IE9. 

Opacity - setting something opacity 0, means it's still there and so will get the clicks. Whereas if you set it to display none, then it will be taken out of the flow of the page and so things behind that now removed element will get the clicks. 

`container = $('.dc_container').get(0);`
This will get the html DOM element (ie the node) within the jquery object. If you wanted to change a CSS style on a jquery element for example, you couldn't do it on the jquery object, so you'd need to target the DOM element within. 

