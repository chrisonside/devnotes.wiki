Animations and performance, 2017

Based on [this google article](https://developers.google.com/web/fundamentals/design-and-ui/animations/animations-and-performance)

>Animating is not free, and some properties are cheaper to animate than others

* Maintain 60fps whenever you are animating

* Ensure that you know the impact of animating a CSS property - [here's a CSS Triggers guide](https://csstriggers.com/)

* Use the `will-change` property to ensure the browser is aware of what you plan to animate

>Wherever possible, **stick to changing transforms & opacity**

Most modern browsers can highly optimise opacity and transform animations, whether the animation is handled by CSS or JavaScript.

#####Avoid animating properties that...

* Change the layout (geometry) of the page
* Or which cause painting

E.g. if you changed the height of an element this is a geometric change that will cause other elements to move - this process is called layout, or reflow in Gecko based browsers like Firefox, and can be really expensive if you pages has lots of elements - the most expensive part (when layout is triggered) is the repainting of the page (or the parts affected), as opposed to the layout operation itself.