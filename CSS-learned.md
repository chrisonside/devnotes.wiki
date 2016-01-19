#CSS

###50% vertical align issues
50% vertical align doesn't work if parent has min-height in %, has to be height in %
absolute positioned divs don't respect padding of parent - unless you forget to position one of the axis (e.g. you forget left: 0;) - then it will respect that padding value. 

###CSS Animations
CSS animations (and transitions) don't work in IE9 - better to use jquery animate effects for more consistent browser support.

###Opacity zero compared to display none
Opacity - setting something opacity 0, means it's still there and so will get the clicks. Whereas if you set it to display none, then it will be taken out of the flow of the page and so things behind that now removed element will get the clicks. 

###Padding-bottom technique - e.g. 16:9 ratio

With the video-container div we used in a project, we set:

width: 100%;
height: 0;
padding-bottom: 56.25%;

This is based on a common technique whereby we set the height of a div based solely on the padding-bottom value (which is relative to the width of a div).

This technique is often used when you have to set the height of a div that only has an absolutely positioned div inside of it (and so would not have a height, as it's child element is out of the flow of the page).

For example, if you set height: 0; padding-bottom: 100%; you'd end up with a square shape, as the padding-bottom would be relative to the width).

So in our video-container div, we are setting a height on the video-container despite it only having an absolutely positioned video object within in.

The padding-bottom: 56.25% means:

    the height of the video container will be 56.25% of it's width
    meaning the video container div will always maintain the 16:9 ratio that videos have, no matter what the width.
    So it's scalable. We didn't set a width for the video-container div, meaning it takes up the width afforded to it by its parent div. But no matter what the width, the height of the div will scale accordingly due to our 56.25% declaration.





