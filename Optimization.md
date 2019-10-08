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

# Memory
System RAM is expected to hold everything. The only thing system RAM can’t do is serve as the memory for the GPU. That means the data is uploaded from system RAM to VRAM, so your graphics data will temporarily be in both places. It’s done for an optimization. The GPU access VRAM way faster than system RAM because the VRAM is on the GPU itself and the system RAM is all the way across a system bus (e.g. PCI-E). [`[1]`](https://jacksondunstan.com/articles/2068)



## How do we influence this
Reuse assets, do modular assets that you can combine different ways to make variations, instead of creating lots of unique ones, which can eat a lot of memory.



### Collisions
If you have too precise collisions it can eat a lot of memory, collision that was generated from the model itself and spawned across the map, may take dozens of MB (and take really huge amount of time on CPU processing). It's preferable to make as simple collision shapes as possible (like a simple conuse for the tree trunk).



### Audio

# Links

[1] [System RAM and VRAM Explained](https://jacksondunstan.com/articles/2068)