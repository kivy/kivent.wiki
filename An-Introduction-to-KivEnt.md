KivEnt is a Game Engine designed for the Kivy Framework

It consists of a set of widgets that work together using an Entity Component architecture to make it easier to build interactive 2d scenes, including optimized renderers that batch all your sprite drawing into a few draw calls, a simple interface with Chipmunk2d for fast physics and collision detection (using cymunk), and a heavily profiled and optimized cython-based particle engine compatible with the .pex format output by several editors both free and commercial (including the kivy based https://play.google.com/store/apps/details?id=org.cbl.particlepanda ), and used by many other 2d engines. 

KivEnt is still heavily in development and there are areas where features or api are lacking. The most glaring of issues:
1. Currently only circle and rectangle collision shapes are supported from cymunk. We have meshes implemented in cymunk, and I hope to provide a nice implementation for the current physics system in the near future.
2. Currently there is no load balancing for particle managers. If a system emits at a rate that exhausts its supply of particles there may be interruptions in effects. 
3. There are no stock sound or music systems. It's not to hard to build these and I have some simple examples, but I have not put significant time into this area.
4. I only support one page atlas at the moment. This is pretty hacky right now and I need to look into this.

With that being said: 
KivEnt in its current state is fairly stable, there are many types of games that can get by with simple circle and box collision and physics, and the renderers give you the speed of constructing the entire draw call in c optimized cython loops and directly submitting this float array to the gpu with the flexibility of controlling everything from python. 

Compiling:
In order to compile kivent you must have both kivy and cymunk built and exported into your environment. We need to cimport some stuff from both of these. Building has only been tested on Ubuntu at the moment. 

Entities:

Components:

GameWorld:

GameSystems in General:

Reserved Systems:
Position, Color, Scale, Rotate
Rendering Systems have been built to refer to these specially built component and data systems to ensure the fastest rendering. 



