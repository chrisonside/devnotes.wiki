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

