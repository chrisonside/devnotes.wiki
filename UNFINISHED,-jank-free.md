
#Jank Free

A few notes based on the <http://jankfree.org/> website

>Modern browsers attempt to refresh content on screen in sync with a device's refresh rate. For most devices today, the screen will refresh 60 times a second, or 60Hz. If there is some motion on screen (such as scrolling, transitions, or animations) a browser should create 60 frames per second to match the refresh rate.

So:
* Most devices have refresh rate of 60Hz
* If you are adding motion to website, you want the browser to create 60 frames per second, to go toe to toe with the device's refresh rate

If your site doesn't keep up with the refresh rate (i.e. your frames take too long for a browser to make), you get JANK - stutters, judders, halting. 

###Runtime performance problems & dropping frames

[Paul Lewis](https://calendar.perfplanet.com/2013/the-runtime-performance-checklist/):
>Delivering an awesome experience at 60fps is the goal, and we’ll target anything blocking us from doing that. To put this another way: any frame that takes longer than 16ms (1/60th of a second) for the browser to generate is a problem. There are several parts of a frame’s life cycle and, unsurprisingly, nearly all of them can cause you to drop frames.

1. Large invalidations of layout and styles

Early in the browser's rendering pipeline, it works out what styles and layout apply to each element. Once the browser has done the hard work of calculating the geometry of the page's elements, if you then use JavaScript to change classes or styles, or use CSS transitions or CSS animations, this throws the browser and causes it to invalidate part/all of its rendering tree. 

The key is how much of the document tree are you invalidating? 

>If you're invalidating the whole document tree, the browser has to recalculate the dimensions and location of every element = a shocking idea, especially if it happens when the browser is doing something like an animation or scrolling.

To see if you're causing large invalidations of layout and styles, you look at the Chrome DevTools Timeline in Frame Mode, & watch out for purple blocks.

In his example he was spending 50ms on layout, as the scope of invalidation was the whole document. ***To hit 60fps you have just 16ms to get all the work done!*** So in that example, he was taking nearly 3 frames for just one piece of work, way too much. 

Fixes:

* Avoid style changes where you can
* If you have to make style changes, apply as close to target element as possible. Tempting to go to the common parent element, but this invalidates a larger part of the document tree than just changing the target elements.
* Consider 'layout boundaries' - this is overkill in most cases though.

2. Layout thrashing

This is even worse than error 1, as you are invalidating several times inside a single frame by putting the browser into a `read-write-read-write cycle`, where you continually read styles and then change element styles.

You want to aim to have your reads first, then do all your writes. 

So example Paul Lewis gave was as follows...

	for (var p = 0; p < paragraphs.length; p++) { var para = paragraphs[p]; var width = div.offsetWidth; para.style.left = width + 'px'; }

So this would trigger a read-write-read-write cycle. Your looping through paragraphs and setting their width to be that of some target div. But the way the code is written, you're forcing the browser to read (var width = div.offsetWidth), and then write (para.style.left = width + 'px') - ***but the write invalidates the read's layout calculations because part of the render tree has changed***. 'So when the browser hits the second paragraph it has to do layout again, and this is once again invalidated by mutating styles.'

Chrome DevTools shows a yellow warning triangle in the Timeline Records to warn you that you triggered a 'forced synchronous layout'. You'll see lots of those yellow warning triangles for each paragraph the browser works on in this example.

Fix
	
You should move the width calculation outside in this example, so that it follows a `read-write-write-write` pattern instead:
	
	var width = div.offsetWidth; for (var p = 0; p < paragraphs.length; p++) { var para = paragraphs[p]; para.style.left = width + 'px'; }
	
>In general you should do all your reads first then do all your writes.

3. Animating layout properties

Think of a browser's rendering pipeline like a waterfall - you should aim to start as low down the waterfall as possible. 

The work that a browser has to fit into a single frame's life cycle is: 

	1. JavaScript
	2. Style calculations
	3. Layout
	4. Paint Setup & Paint
	5. Composite
	
You can visualise that waterfall in DevTools![DevTools example](https://calendar.perfplanet.com/wp-content/uploads/2013/12/paul/devtools-waterfall.jpg)

Different CSS properties cause the workload to start at different points on the waterfall. So if you animate width, height or position, the browser starts at the layout level, followed by the painting and composite layers. 

>you want to limit animations to anything can be done entirely in the composite part of the pipeline; they are typically GPU-assisted and therefore awesome.
	

4. Paint Storms

So where the browser has to repaint a large part (or all) of the viewport in every frame.

Changing visual properties of an element (background, text color, border radius, shadows) will trigger a paint. 

Elements are grouped into layers so you might end up painting several elements by changing just one. 

The browser throws an area around repainted elements. It's a union operation though so if you have a repainted element in the bottom right of your screen and a repainted element in the top left of your screen, the area to be repainted is the whole screen = expensive. 

So if you show paint rectangles in DevTools - and if you see a full screen flash of red = Paint storm.

Common cause = header that sticks on scroll. The browser would union the header (which needs to be repainted during the scroll) and the newly appearing content at the bottom of the screen => the whole page is now considered dirty and has to be repainted. 

The way around this is to promote the elements that need to be repainted on their own composited layer. This isolates them and won't affect anything else if they need to be repainted. Common ways to promote an element to its own layer in the compositor are: 
	
	-webkit-transform: translateZ(0)
	i.e. a 3D transform

On High DPI devices Chrome automatically promotes fixed position elements, but it doesn't on Low DPI devices because it drops text anti