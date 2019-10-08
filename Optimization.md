Gathered from all over the web, attached links to the original texts.

**Objective**: give the artists a knowledge on what’s going on, how they can make a big impact on a game’s performance and why some things are done one way, not the other.



# FPS vs MS
### Frames per second (FPS)
One of the most common benchmarks used in measuring the graphics performance of a video game is the [frame rate](https://en.wikipedia.org/wiki/Frame_rate) or frames per second. 

> FPS is the number of times the image on the screen is refreshed each second.

**However using FPS as the performance measurement is wrong most of the time.** FPS measurement is not uniform and saying "performance increases by 5fps" when you talk about going up from 10 to 15fps means huge 33.34ms increase, while if you talk about 55 and 60 fps, it gives 1,5ms.

Having 60fps target, you have 16.67ms limit for all your processing.

### Milliseconds per frame (ms)
The inverse of the frames per second (FPS) gives us the seconds per frame (SPF); there are 1000 milliseconds in a second.
```
1000/fps = ms/frame
60fps means 1000/60 = 16.666ms per frame
```
While the frames per second increase, the number of milliseconds decreases at a slower rate:
```
60fps = 16.67ms
50fps = 20ms
40fps = 25ms
30fps = 33.34ms
20fps = 50ms
10fps = 100ms
```

Here's an [article](http://renderingpipeline.com/2013/02/fps-vs-msecframe/) on the topic for further reading.

## How do we influence this

**FPS drops are caused by CPU and GPU taking longer time to process the frames.**

* For CPU, most demanding are _draw calls_, positions and visibility, such as: physics, AI, skeletal animations, projectiles, etc.
* GPU is often limited by _fillrate_ or memory _bandwidth_. Typical problems are lighting, dynamic shadows or translucency.

### Polycount & LODs
A Level of Detail model ([LOD](http://wiki.polycount.com/wiki/LOD)) is a lower-resolution version of a game model. 

LOD0 is the original mesh, the higher the LOD the fewer vertices to be processed. This leads to big performance improvements by **reducing the cost on the CPU and GPU vertex processing**.

GDC [presentation](https://www.gdcvault.com/play/1017873/LOD-Techniques-for-Boosting-Rendering) from Simplygon about LODs and how they affect overshading.


General advises:

* Watch the number of vertices and faces of the models, check for the **polycount limits**. Reduce tris and remove polys of the model which are never visible.
* Make sure that all of the models have **LODs** (Except the very simple ones like blocks). Look for your models LODs distances, for example you may have the model on such a distance where it's already 100px small on the screen but still is in LOD0 with 10k tris.
* Do not leave **hidden objects** and vegetation under terrain or inside other objects, and preferably terrain parts under objects. It wastes the CPU and GPU processing time for nothing.
* Make assets **modular**. Keep the number of different materials per scene low, and share as many materials between different objects as possible.
* Use **bilboards** on distance to fake detailed geometry. 

### Overshading
Overshading is caused by tiny or thin triangles and can really hurt performance by wasting a significant portion of the GPU’s time. Overshading is a consequence of how **GPUs process pixels in quads, blocks of 2x2 pixels**. It’s done like this so the hardware can do things like comparing UVs between pixels to calculate appropriate mipmap levels. `[3]`

This means that if a triangle only touches a single pixel of a quad, the GPU still processes the whole quad and just throws away the other three pixels, **wasting 75% of the work**. `[3]`

> Small triangles are bad for performance. 

Filling the frame buffer with anything larger than 16 by 16 tiles have no effect on the GPU performance. The primitive minimum size in pixels is pretty much the same for all vendors. Covering less than 8 by 8 pixels, with two triangles starts to have a significant impact on performance and it grows exponentially. `[4]`

> In the meantime, if we want some good primitive performances, let's set the minimum target to about 8 by 8 pixels per triangles on screen. `[4]`

Tiny triangles are also a problem because GPUs can only process and rasterize triangles at a certain rate, which is usually relatively low compared to how many pixels it can process in the same amount of time. With too many small triangles, it can’t produce pixels fast enough to keep the shader units busy, resulting in stalls and idle time – the real enemy of GPU performance. `[4]`

### Culling
[Culling explained](https://docs.cryengine.com/display/SDKDOC4/Culling+Explained) on Crytek docs.

Culling is completely excluding objects from processing when they are outside the view. This is an effective way to reduce both the CPU and GPU load.

When multiple meshes are merged into a single object, their individual bounding volumes must be combined into a single large volume that is big enough to enclose every mesh. This increases the likelihood that the visibility system will be able to see some part of the volume, and so will consider the entire collection visible. That means that it becomes a **draw call**, and so the vertex shader must be executed on every vertex in the object - even if very few of those vertices actually appear on the screen. This can lead to a lot of GPU time being wasted because the vertices end up not contributing anything to the final image. `[3]`



### Opacity & Overdraw
Overdraw happens when the same **pixel is drawn multiple times** (when objects are drawn on top of other).

The thing that impacts the **fillrate** the most is **transparent** stuff like particles with alpha blending. Limit the amount of opacity maps you use and their impact on the scene. If your map has a lot of opacity it’s better to add a few extra cuts and reduce the opacity area than to save a few polygons.

There's an [article](http://realtimecollisiondetection.net/blog/?p=91) on particle optimizations for the further reading



### Lighting & Shadows
Static lights are  the fastest, dynamic lights are more costly. Try to avoid lighting spheres or conuses to overlap each other. Reduce lights amount and cast distance as much as possible.

> Bake as much lighting effects as possible. 

Lights can optionally cast shadows. This gives them greater realism but has a **bigger performance cost**. Lights and realtime shadows have a big impact on performance, these effects give extra draw calls for the CPU and extra processing on the GPU. 

> Disable shadow casting where possible.

Soft shadows have a greater rendering overhead than hard shadows but **this only affects the GPU and does not cause much extra CPU work**. `[6]`

# Memory
System RAM is expected to hold everything. The only thing system RAM can’t do is serve as the memory for the GPU. That means the data is uploaded from system RAM to VRAM, so your graphics data will temporarily be in both places. It’s done for an optimization. The GPU access VRAM way faster than system RAM because the VRAM is on the GPU itself and the system RAM is all the way across a system bus (e.g. PCI-E). [`[1]`](https://jacksondunstan.com/articles/2068)



## How do we influence this
Reuse assets, do modular assets that you can combine different ways to make variations, instead of creating lots of unique ones, which can eat a lot of memory.



### Collisions
If you have too precise collisions it can eat a lot of memory, collision that was generated from the model itself and spawned across the map, may take dozens of MB (and take really huge amount of time on CPU processing). It's preferable to make as simple collision shapes as possible (like a simple conuse for the tree trunk).



### Audio

# Links

[1] [System RAM and VRAM Explained](https://jacksondunstan.com/articles/2068)