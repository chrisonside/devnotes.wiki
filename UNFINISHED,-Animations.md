#Animations

<http://www.webdesignerdepot.com/2015/05/the-ultimate-guide-to-web-animation/>

###Why animate?

The illusion of motion, when applied correctly, is what tells the users that they have actually done something. They have successfully interacted with the interface, and have caused something to change.


###History of animations

* 1987 animated gifs
* Flash..
* JavaScript based animations (e.g. dropdown menus)
* 2009 first public draft of CSS animation spec released

Now: 

* CSS animations commonplace - including ability to force hardware rendering
* More intricate CSS animations like combining CSS animations with SVG files
* JavaScript libraries to extend basic animation functionality (e.g. GSAP and Velocity.js)


###Different types of animation usually used on the web:

<http://www.webdesignerdepot.com/2015/05/the-ultimate-guide-to-web-animation/>

#####1). Interface Element Animation (most common, most useful)

* let's users know that their action has been registered
* in world of flat design, this animation gives users feedback that an element is interface not just decoration
 
#####2). Waiting animations
* e.g. AJAX loading animation

#####3). Story-telling animations

* Such as triggering animations as a user scrolls down a page, like photos scrolling up into view as a certain point is passed on the text.
* These can work well, but only if they don't impact on the site's performance, and only if the animations work well and enrich the page's content. Don't make it hard for people to find things!

#####4). Purely decorative animations
* Arguments against - it's distracting, & you want people focusing on what you really want them to notice, and your calls to action.
* If you do use it, better to use it after user does something specific

#####Don't do splash screen animations!

#####Animation works well in ads, where you're fighting for your space to be seen...

##Techniques/Guidelines

* Avoid choppy animations - `no animation is better than slow animation`
* Don't ever make people wait for website to load because you have so many animations loading up.
* Small, unobtrusive animations work better. Most websites don't need any animation beyond that required to make UI elements feel real.
* Animations should happen fast - i.e. the actual time an object spends in motion. Any longer than milliseconds and people lose patience, things will feel slow. Especially true for elements that people will use repeatedly - the animation will quickly lose appeal. 
* A nice animation is to make things bounce a little, especially if they've been moving vertically.
* Also when you're making objects move, ease them in using CSS - this reflects movement in real life.


#####When to use CSS Animations/JS/JS library

Where hardware acceleration and performance are concerned, CSS is almost always better than JavaScript. https://css-tricks.com/myth-busting-css-animations-vs-javascript/

Whenever you have a choice, use CSS-based animation, and use JS as a fallback.

<https://css-tricks.com/myth-busting-css-animations-vs-javascript/>
People used to use jQuery to animate - fade this, expand this etc. But jQuery (pre jQuery 3.0) is considered slow in terms of animation performance.

Before jQuery 3.0, jQuery.animate() is very slow - you'll get a tenfold performance boost from using CSS animations instead.

CSS animations are significantly faster than jQuery

But the javaScript based [GSAP](http://greensock.com/gsap) is even faster than CSS animations! 

######Simple animations

```For simple transitions between two states (i.e. rollovers or expanding menus, etc.), CSS Transitions are great.```

######Sequencing animations

CSS animations - for sequencing things, however, ```you generally need to use CSS keyframe animations which force you to define things in percentages```


People needed more complex sequencing and better performance. jQuery isn't that. 

CSS animations and transitions are a solution
	- Mobile friendly
	- Hardware accelerated


https://www.urbaninsight.com/2013/01/04/improving-html5-app-performance-gpu-accelerated-css-transitions
Most modern devices have not only a CPU, but also a GPU.  The sole purpose of the GPU is to effectively take over from the CPU the burden of heavy calculations involved in graphical rendering.The latest versions of the popular browsers such as Firefox, Chrome, IE9, Safari and Opera are capable of enabling hardware acceleration.
GPU acceleration can be triggered when executing the following tasks:
CSS3 transitions
CSS3 3D transforms
Canvas Drawing
WebGL 3D Drawing
When deciding how your HTML markup should be generated, keep in mind that in order to maximize performance you want GPU acceleration enabled on as few HTML elements as possible.
The strongest CSS indication for the browser to enable hardware acceleration is that of 3D Transformation. To activate the GPU for compositing a HTML element we can apply the following CSS rule on an element.

transform: transale3d(0,0,0); 






http://blog.teamtreehouse.com/increase-your-sites-performance-with-hardware-accelerated-css
Ever wondered how some CSS animations run so smoothly in the browser?

CSS animations, transforms and transitions are not automatically GPU accelerated, and instead execute from the browser’s slower software rendering engine. So what exactly forces the browser to swap to GPU mode? Many browsers provide GPU acceleration by means of certain CSS rules.

Currently, browsers like Chrome, FireFox, Safari, IE9+ and the latest version of Opera all ship with hardware acceleration; they only use it when they have an indication that a DOM element would benefit from it. With CSS, the strongest indication is that a 3D transformation is being applied to an element.

For example:

.cube {
   -webkit-transform: translate3d(250px,250px,250px)
   rotate3d(250px,250px,250px,-120deg)
   scale3d(0.5, 0.5, 0.5);
}
In some cases, you might not want a 3D transformation on the element, but still take advantage of GPU acceleration. That’s when a few simple CSS properties come in handy that trick the browser into triggering GPU acceleration.

Even though we’re not animating an element in 3D space, we can enable 3D rendering. At the very least, the transform: translateZ(0); declaration triggers GPU acceleration in modern desktop and mobile browsers. This seems to be the most effective way of triggering GPU acceleration (all vendor prefixes included):

.cube {
   -webkit-transform: translateZ(0);
   -moz-transform: translateZ(0);
   -ms-transform: translateZ(0);
   -o-transform: translateZ(0);
   transform: translateZ(0);
   /* Other transform properties here */
}

In Chrome and Safari we might see a flickering effect when using CSS transforms or animations. The following declarations can be used to fix the issue:

.cube {
   -webkit-backface-visibility: hidden;
   -moz-backface-visibility: hidden;
   -ms-backface-visibility: hidden;
   backface-visibility: hidden;

   -webkit-perspective: 1000;
   -moz-perspective: 1000;
   -ms-perspective: 1000;
   perspective: 1000;
   /* Other transform properties here */
}
Another method that seems to work well in WebKit-powered desktop and mobile browsers is translate3d:

.cube {
   -webkit-transform: translate3d(0, 0, 0);
   -moz-transform: translate3d(0, 0, 0);
   -ms-transform: translate3d(0, 0, 0);
   transform: translate3d(0, 0, 0);
  /* Other transform properties here */
}
Native mobile applications also make good use of the device GPU –– that’s why they’re known to perform slightly better than Web apps. Using hardware acceleration can be especially useful on mobile devices because it helps reduce resource consumption on the device.






<http://blog.teamtreehouse.com/create-smoother-animations-transitions-browser>

In order to achieve smooth transitions and animations, a browser needs to avoid doing extra work on its main thread, the part that’s in charge of handling tasks like JavaScript, style calculations, layout, painting and compositing (more on these later). Fortunately, modern browsers are able to offload certain tasks from the main thread by delegating them to the GPU to handle compositing.

When we animate an element, the browser has to re-evaluate the page — frame by frame — to determine if and how the element has affected the flow of nearby elements and the overall page, then recalculate the positions and geometries of those elements. This process is called reflow.

The browser also looks for areas that need to be re-repainted due to changes in an element’s color or background properties. Every time a repaint or reflow happens, the browser has to composite those areas all over again. These reflows and repaints can be “expensive,” making our animations and transitions appear janky.

The key to great animation performance is keeping the number of areas being reflowed and repainted as low as possible. But how do we know if the browser is doing more repainting and reflowing than it needs to?

The goal is to keep the browser’s paint times as low as possible and frame rates at or near 60 frames per second (FPS).






Degrading Gracefully

CSS Transitions and transformations degrade gracefully for older browsers so you don’t have to be afraid of using them, but if you want to provide the same animated presentation you can always use jQuery animations. Libraries such as Modernizr can help you decide what to do.


	
CSS transform property
	e.g. animate scale, rotation or position (with translate)
	Fine for simple animations that animate the entire transform state. But if you want to animate properties independently on a single element, with different timings and easing, you'd have to look at javaScript.
	
Hardware acceleration with CSS animations

GPU is optimised for tasks like moving pixels around and applying transforms. 

So modern browsers try to offload these tasks from CPU to GPU.

Isolate animated elements onto their own GPU layers. 

GPU will composite pixels on that layer together and instead of calculating every single pixel 60 times per second it can move the chunk of pixels super easily.

Don't give every element it's own layer as GPU's have limited video memory! (which would slow your site down)

**Declaring your animations in CSS allows the browser to determine which elements should get GPU layers and divvy them up accordingly.**

Not all CSS properties get GPU boost! Most don't...

These do

* Transforms (scale, rotation, translate, skew)
* Opacity
* Filter

An example of animating transform translate and opacity - <http://codepen.io/ariya/pen/ofDIh>, from <https://ariya.io/2014/02/tricks-for-gpu-composited-css>


There's a substantial lag in the initial animation startup with CSS animations as the browser calculates layers and uploads the data to the GPU. <https://css-tricks.com/myth-busting-css-animations-vs-javascript/>

<https://www.sitepoint.com/introduction-to-hardware-acceleration-css-animations/>

Forcing an Element to Be Rendered in GPU
In certain cases, it may be required to render an element in the GPU even before the animation has begun. This helps avoid the first repainting operation caused by the new layer creation. To achieve this, the so called “transform hack” may come in handy.

.example1 {
  transform: translateZ(0);
}

.example2 {
  transform: rotateZ(360deg);
}
What this does is let the browser know that we want to perform a 3D transform. This makes the browser create a separate layer and move the element to the GPU beforehand, thus triggering hardware acceleration.

This technique can also be useful when the repainting of one element is too expensive due to another element behind it. 	

```Still, for a buttery smooth 60 fps interface, web developers need to ensure that certain rendering operations are GPU friendly.```


<https://css-tricks.com/myth-busting-css-animations-vs-javascript/>
3D transforms faster when animated with CSS animations than with javaScript.

I'd encourage you to do your own testing to see which technology delivers the smoothest animation in your particular project(s). Don't buy the myth that CSS animations are always faster, and also don't assume that the speed test above reflects what you'd see in your apps. Test, test, test.


It is becoming increasingly common to animate canvas-based objects and other 3rd-party library objects but unfortunately CSS animations can only target DOM elements. That means that if you invest a lot of time and energy in CSS animations, it won't translate to those other types of projects. You'll have to switch animation tool sets.

You can't animate the scroll position with CSS animations - use javaScript for this.

```Are CSS animations "bad"? Certainly not. In fact, they're great for simple transitions between states (like rollovers) when compatibility with older browsers isn't required. 3D transforms usually perform very well (iOS7 being a notable exception), and CSS animations can be very attractive for developers who prefer putting all of their animation and presentation logic in the CSS layer. However, JavaScript-based animation delivers far more flexibility, better workflow for complex animations and rich interactivity, and it often performs just as fast (or even faster) than CSS-based animation despite what you may have heard.```

But it's no longer a choice between jQuery and CSS Animations; JavaScript-based tools like GSAP or velocity.js open up entirely new possibilities and wipe out the performance gap.
	 
So if you want to do a simple animation, use CSS. 

If you want to do something much more complex, with seuqencing etc, go for velocity.js or GSAP. 

jQuery 3.0 Animations now use requestAnimationFrame which is way better than it's previous animate method. So that is an option. And you can do your own basic sequencing in javascript if you wanted - for instance listening for a CSS animation to finish, or running two animations, the second one having a delay that allows for the first animation to run.. 



<http://blog.teamtreehouse.com/create-smoother-animations-transitions-browser>

However, forcing too many compositing layers with translateZ() or translate3d() may also result in poor rendering performance.
For example, giving every child element in an animation transform: translateZ(0), when adding it to the parent element is all that’s necessary. Too many layers force longer composite times, which leads to choppy animations.

Animating or transitioning properties like margin, padding, border, position, font-size — even width and height will affect layout and cause reflows. And properties like visibility, border-style, border-radius and background will affect painting.

So it’s always best to animate or transition the two properties that affect compositing: transform and opacity. Doing so prevents the browser from having to do a repaint or reflow on every frame and, because the site’s textures are already on the GPU, the browser does less work to recomposite and draw pixels to the screen.






https://blog.alexmaccaw.com/css-transitions

/* CSS */
.element {
  opacity: 0.0;
  transform: scale(0.95) translate3d(0,100%,0);
  transition: transform 400ms ease, opacity 400ms ease;
}

.element.active {
  opacity: 1.0;
  transform: scale(1.0) translate3d(0,0,0);
}

.element.inactive {
  opacity: 0.0;
  transform: scale(1) translate3d(0,0,0);
}

// JS with jQuery
var active = function(){
  $('.element').removeClass('inactive').addClass('active');
};

var inactive = function(){
  $('.element').removeClass('active').addClass('inactive');
};
In the example above, we’ve got two different transitions, the element slides up when activated, and fades out when deactivated. All the JavaScript does is toggle the two classes active and inactive.


 
 
https://blog.alexmaccaw.com/css-transitions

Transitioning certain properties, such as left and margin causes the browser to recalculating styles every frame. This is fairly expensive, and can lead to unnecessary re-paints, especially if you have a lot of elements on the screen. This is especially noticeable in less powerful devices, such as mobiles.

This solution is to offload the rendering to the GPU using CSS transformations. In simple terms, this turns the element into an image during the transition, avoiding any style recalculations which greatly increases performance. A simple way of forcing the browser to hardware render an element is to set the transformation’s z axis, which you can do with translate3d:

transform: translate3d(0,0,0);

It’s worth noting that the translate3d hack is becoming less relevant. In fact recent builds of Chrome automatically use the GPU for opacity and 2d transitions. iOS6 Safari has explicitly disabled this trick, and requires yet more workarounds.




To take advantage of GPU rendering, you’ll need to avoid style recalculations by using CSS transformations rather than properties like width. 


Transitions timings
So far we’ve been using some of the browser’s pre-defined timing functions: linear, ease, ease-in, ease-out and ease-in-out. For more complex timing functions we’re going to have to write our own timing function by specifying four points along a cubic-bezier curve.









https://robots.thoughtbot.com/transitions-and-transforms
CSS transitions and CSS transforms: the CSS power couple
```So what are transforms and transitions? At their most basic level, transforms move or change the appearance of an element, while transitions make the element smoothly and gradually change from one state to another.```


Let’s start with CSS transitions. Transitions are the grease in the wheel of CSS transforms. Without a transition, an element being transformed would change abruptly from one state to another. 

Transforms need transitions! 

But transitions can be used alone, such as to transition a button color on hover. 

Here’s the full shorthand sequence. Again, the first two properties are required.


div {
  transition: [property] [duration] [timing-function] [delay];
}

transition-timing (optional)

The transition-timing-function property allows you to define the speed of the transition over the duration. The default timing is ease, which starts out slow, quickly speeds up, and then slows down at the end. The other timing options are: linear, ease, ease-in, ease-out, and ease-in-out.

For more advanced timing options, you can define a custom timing function with a cubic-bezier.




https://robots.thoughtbot.com/transitions-and-transforms

now let’s look at CSS transforms - how to make an element change from one state to another. With the CSS transform property you can rotate, move, skew, and scale elements.

Don't forget the transition though or it'll be abrupt 

Combining transforms

You can combine multiple transforms by using the transform shorthand or the matrix method.

Shorthand

The transform shorthand allows you to string the various transform methods into one property.

div {
  transform: rotate(90deg) scale(2) translateY(-50%) translateX(50%);
}





Frames count (e.g. 60fps) relates to the whole page, not to individual elements. 
Turn this on with Timeline -> Rendering, then tick the FPS meter on

Note that frames meter & Timeline can use up lots of power on your Chrome, so don't use it all the time. Also if you have millions of tabs open then this can affect the Timeline and FPS as you're computer will be doing all sorts of work already.  

Check out the video Nicola sent about spotting bottle necks and fixing them
https://www.youtube.com/watch?v=obtCN3Goaw4

Also the flipping animations technique that Nicola used in the PWA project
https://aerotwist.com/blog/flip-your-animations/

And Nicola's link on high performance Parallax 
http://morris-digital.co.uk/blog/super-simple-60-fps-parallax/

Also Nicola's workaround to stop repaints on having a fixed letterbox style background image at the top of the page
https://opitrendobsessed.marieclaire.co.uk/
That parallax site also has a cool technique - http://morris-digital.co.uk/blog/super-simple-60-fps-parallax/

Key thing to remember when doing parallax, is that javaScript is single threaded, and so if you're doing everything in javascript, it's going to judder as it handles the scroll handler and then subsequent effects. So handle the scroll handler in javaScript sure, but then trigger things in CSS (like adding or removing classes) and let the CSS handle the view changes.

When it comes to lazy loading, requestAnimationFrame is your friend (it's included in jQuery 3.0)- it's more efficient as it will wait till there's a free space on the thread to make the image request, rather than just bung it all up and make your scrolling on the site choppy. 





