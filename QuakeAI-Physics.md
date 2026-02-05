# QuakeAI Physics

In this section, we will describe physics aspects of the implemented QuakeAI mod and compare it with the original Quake3 Arena. The idTech3 engine uses a tightly coupled system of BSP-based geometry which is compiled into bsp files, known as Binary Space Partitioning. BSP are precomputed trees that were used for optimizing the rendering and collisions. It basically divides the map in real-time for rapid visibility determination and collision detection. From this file we can extract two kind of surfaces:

- Brush-Based Meshes: The world is constructed using convex polygonal brushes. A brush is a solid convex shape defined by planes which are the fundamental building blocks of Quake maps. Aside from world geometry, there are also triggers and volumes (water, lava, slime) defined as brushes.
- Bezier Patch Meshes: The engine supports curved surfaces (patches) which are tessellated geometries visualized as smooth curves and constructed using triangle meshes. The trade-off for having smoother surfaces is that it requires more computational processing than convex geometry.

As we know, the integrated physics libraries in the game engine have already implemented convex and triangle meshes. We only need to load the entire .bsp file map into the physics system without the need of using the BSP tree optimizations as the physics libraries will handle it internally. In the next video, we have a camera flying over the map and displaying the physics geometry wireframe so we can easily identify convex and curved surfaces.

<img width="886" height="543" alt="image" src="https://github.com/user-attachments/assets/1f30aba2-4dcd-4d37-bad8-c886bd403905" />
Link video: https://youtu.be/nx_iYc7g59g

We need to be aware that the way in which character controllers interact with the map geometry differs from each physics system. In order to have an appropriate collision detection and response for each physics manager, we had to specify individually which parts of the geometry can be included (either convex or patch) or ignored.