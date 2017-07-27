# 3d in the browser

So computers have a CPU and a GPU.

Web browsers traditionally take advantage of the CPU for processing their 2D graphics. But the CPU is not built to handle anything more complex than simple 2D graphics, and even these can be expensive to compute. 

There are various techniques to use the GPU for smoother animations in CSS. 

And nowadays the browser can access the GPU using WebGL for 3d processing. 

## WebGL

* webGL is hard to use in its raw form
* has not great documentation!
* It's a port of openGL into the browser. 
* Doesn't have 1-to-1 feature parity with openGL, but still powerful.
* OpenGL is a graphics technology used for realtime 3d games, so any game you play on a MAC or IOS, or even some gaming consoles, will involve openGL heavily. 

So the openGL tech is now in the browser via webGL. 

The 3d effect of webGL is like in video games where frames are rendered at 30-60 frames per second and everything has to happen in realtime. 

## Three.js

Three.js is just one of the frameworks available which makes webGL easier to work with - otherwise you'd have to code webGL in its pure form, which is tricky. 

It's all about building out scenes.

* So you use a canvas context - Three.js embeds a canvas onto the page
* Three.js also gives you your webGL rendering engine - otherwise (if you coded straight in webGL) you'd have to build your own rendering engine. 

Other key components include: 
* A mesh for geometry (so you'd likely have the mesh file in a models folder in your project) which you'd generate and export via something like Blender)
* Orbit controls (unless you have very specific camera controls that you want to build out, you should avoid writing this orbit controls code yourself - Three.js provides orbit controls and for simplictiy, best to use those.  )

##### Blender

Blender is a free 3D modelling application


 


