60 FPS Web Animations & Interactions

Based on [this article](https://blog.algolia.com/performant-web-animations/)

>60 FPS is the generally accepted target for achieving a natural feel

Main goal in achieving 60FPS is to limit the amount of work required of the browser.

### How a browser generates pixels

On initial load, the browser:

1. downloads and parses HTML
2. creates `content tree` of DOM nodes
3. At same time, style info is parsed and calculated to start generating `render tree`.
4. A layout process then happends
5. Painting
6. Compositing

>The browser's rendering engine is usually pretty efficient and may build parts of the render tree before all the HTML is parsed. So to make it a better user experience, the content tree, render tree, layout and paint process is a gradual process, where the rendering engine tries to display content on screen ASAP, and so won't wait till all the HTML is parsed before starting to layout and paint the initial parts of the page.

Note - great article on what the DOM is - https://css-tricks.com/dom/

#### LAYOUT process

The render tree contains rectangles with visual attributes like color and dimensions, and the rectangles are in the correct order to be displayed on screen.

Once the render tree is completed, a layout process happens, where the position & size of each DOM node is calculated (from top left of the page downwards). This repetitive calculation of element size and co-ordinates (position) creates the layout. 

The calculation can usually be done in one pass, but depending on flow of elements might require additional passes.

>You should limit (or avoid altogether if possible) layout changes as they are expensive because element placement is highly interdependent. <https://blog.algolia.com/performant-web-animations/>

Elements that change (and their children) are marked by the browser as dirty. 

2. PAINT

After the layout is created, the content is actually displayed on screen by the painting process. 

>Here the render tree is traversed and each node is painted using the UI Backend layer. 
<taligarsiel.com>

Like layout, painting can also be global (entire tree) or incremental - incremental being where some of the renderers change in a way that does not affect the WHOLE tree (but can be very expensive!). 

>The changed renderer invalidates its rectangle on the screen, causing the browser to see it as a 'dirty region' and generate a paint event. The browser tries to handle these dirty regions cleverly by grouping several regions into one larger rectangle, attempting to limit the work when this dirty area has to be re-painted. Repaints are expensive though, avoid if at all possible! 

Also note that if an element needs repainting and has children, these are likely getting repainted too. 

3. Composite

Finally, the painted elements are composited (combined). 

Default is that all elements are painted into a single memory layer. 

However, you can separate elements into `compositor layers` - this way, updates will only affect the elements on that respective layer. 

The CPU (central processing unit) draws the layers, while the GPU generates the layers. 

It sounds like you can get the renderer's compositor to use the GPU to perform its drawing step. Compositing is happening on the GPU via calls to the platform specific 3D APIs (Web GL, or D3D on Windows)

>Using the GPU to composite the contents of a web page can result in very significant speedups. <https://www.chromium.org/developers/design-documents/gpu-accelerated-compositing-in-chrome>

### Takeaways:

* Layout changes are expensive - avoid them! 
* Repaints are expensive - avoid them!
* Changes to GPU-composited layers are the least expensive

<https://csstriggers.com/>

>As composite level changes are the most performant, the only properties that should ever be changed are those that ONLY TRIGGER COMPOSITING - i.e. Opacity and Transform.

### Gotchas

[Great Paul Lewis article](https://developers.google.com/web/fundamentals/performance/rendering/stick-to-compositor-only-properties-and-manage-layer-count>)

>Compositing is where the painted parts of the page are put together for displaying on screen. 
There are two key factors in this area that affect page performance: the number of compositor layers that need to be managed, and the properties that you use for animations.

He says to: 

* Stick to `transform` and `opacity` changes for animations
* Promote moving elements with `will-change` or `translateZ`
* Only promote when necessary - over promotion will kill performance as layers require memory and management

**The reason opacity and transform are the only properties that should be changed for animation purposes, is that they are only triggering composting, as opposed to re-paint or re-layout too.**

The challenge is to think of creative ways you can use transform and opacity, to achieve the animation affect you want, avoiding the need for anything that causes a re-layout or re-paint.

E.g. so instead of adding class that changes left position of a div by 10px, it's much better to apply a class that changes position via `transform: translateX(10px)`.

`Note - transition is a friend of animating opacity and transform!`

.div {
transform: translateX(0px);
position: absolute;
transition: .4s;
&.animated {
transform: translateX(20px);
}
}

###Transformation

Has all kinds of possibilities, you can: 

* position an element
* scale it
* rotate it
* skew it
* apply 3d matrix transformation

###Opacity

Changing the `opacity is way more performant that changing display or visibility properties`.

Again `transition is used`, as well as `pointer-events`. 

.mobile-menu {
opacity: 1;
transition: .2s;
&.is-closed {
opacity: 0;
pointer-events: none; 
}
}

See <https://blog.algolia.com/performant-web-animations/> for great example she gave of getting nice box shadow effects by altering the opacity of a psuedo element that contains a box-shadow.

##Forcing promotion

As per the Paul Lewis article, you can manually promote elements to their own compositer layer, `telling the browser to keep an eye out for an element that will change`, and helping ensure the element is always painted and ready.

As well as telling the browser to keep an eye out for our elements that will need a little help in their transform or opacity animations, you can promote any element that might change/animate in some manner that will be paint expensive (e.g. if you have a position: fixed sticky header, or if you use overflow: scroll - both are very expensive as they trigger layout, paint and compositing). You might for example see position fixed elements shimmer or flicker as user scrolls - this can be reduced by promoting that element.

####will-change

Previously devs used to trick the browser into promoting elements to a new compositer layer via `backface-visibility: hidden;` or `transform: translate3d(0,0,0)`.

`Now though, browsers have an explicit property to give the browsers heads up as to what kind of optimizations will be needed ahead of time, so that they are ready when the animation comes`. 

You can provide a value/values for the property that will change, or `auto` is helpful as it says to just apply the default standard optimisations.

.div {
will-change: auto;
}

or you could have: 

.div {
will-change: 'transform, opacity';
}

As Paul Lewis says, will-change optimisations are resource heavy - `will-change implies an element is always moments from changing` - so don't overuse it or your performance will nosedive, especially on mobile!

#CSS (declarative) Vs JavaScript (imperative) animations

Generally speaking, CSS animations are the more performant option. 

CSS animations are declarative - you tell the browser what to do, and it knows the full extent of the animation, including the end point. This allows the browser to make optimisations. 

(Unlike JavaScript), CSS animations run off the main thread, and so aren't blocking more important work occurring.

`Best thing to do currently is to toggle classes in JS, that harness declarative animations in CSS.`

###Keyframes & CSS animations

As above, CSS animations are declarative - you tell the browser what to do, and it knows the full extent of the animation, including the end point. This allows the browser to make optimisations. 

You can create some very cool animation effects that give you more control over the timing, iteration and so on, by using Keyframes in combination with CSS animations. 

So in this example she was still animating the transform property, but fine tuning the animation using Keyframes. You can use JS to apply the class that kickstarts the keyframe. From <https://blog.algolia.com/performant-web-animations/>:

@keyframes spin {
    from {transform: rotate(0deg);}
    to {transform: rotate(360deg);}
}
.box {
   animation-name: spin;
   animation-duration: 3ms;
   animation-iteration-count: infinite;
   animation-timing-function: linear;
}

###Imperative Animations (i.e. JS)

Imperative Animations tell the browser `how` to perform the animation.

JS animations are run on the main thread though - as a result they are more likely to drop frames, and are generally less performant.

You'd maybe consider using JS animations `where CSS animations would grow too unwieldy or when more control is needed`. <https://blog.algolia.com/performant-web-animations/>

If you do choose JS animations, you do have options to allow the browser to optimize for performance:

`requestAnimationFrame` - `the setTimeout of the modern age` - a native API for running an animation that will theoretically be called at 60 FPS - `however in practice it requests animation drawings at the next available opportunity - there is no set interval. The browser optimizes by grouping changes into a single repaint, saving on CPU cycles`. <https://blog.algolia.com/performant-web-animations/>

Paul Lewis - `requestAnimationFrame handles the visual updates at the most convenient time for the browser`.

requestAnimationFrame can be called recursively, and you `should consider using it for performance intensive events like scroll or resize, as opposed to binding directly to the scroll or resize event` - this is what Nicola was talking about when we discussed the new content hub that would listen for the scroll event and fade in pictures accordingly. 

Follow this blog by Paul Lewis to see how the above should be done <https://www.html5rocks.com/en/tutorials/speed/animations/>




###Web Animations API

Bleeding edge stuff currently, but will likely be a key player in future. Allows you to `harness the performance of CSS, within JS`.


