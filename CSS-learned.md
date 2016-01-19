#CSS

###50% vertical align issues
50% vertical align doesn't work if parent has min-height in %, has to be height in %
absolute positioned divs don't respect padding of parent - unless you forget to position one of the axis (e.g. you forget left: 0;) - then it will respect that padding value. 

###CSS Animations
CSS animations (and transitions) don't work in IE9 - better to use jquery animate effects for more consistent browser support.

###Opacity zero compared to display none
Opacity - setting something opacity 0, means it's still there and so will get the clicks. Whereas if you set it to display none, then it will be taken out of the flow of the page and so things behind that now removed element will get the clicks. 




