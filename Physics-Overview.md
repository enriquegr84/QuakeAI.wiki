**_Game Physics_** involves the introduction of the laws of physics into a game engine for the purpose of making the game appear more realistic to the observer. Typically, game physics simulation is only a close approximation to actual physics and computation is performed using discrete values at optimal update rate for gameplay. As the processor speed is more important than the simulation accuracy, physics engines are designed to produce results in real-time at expenses of a real-world physics approximation. The simulation progresses at a timestep, that is the time interval between updates or delta time, which can be either fixed or variable. A variable timestep means that the game state is updated once per tick and the time interval is calculated from the previous update. A fixed timestep updates the game state a variable number of times per tick at the same time interval. The engine works with a variable delta time and physics simulation results may vary depending on the timestep rate, i.e. slow computers will experience undesired physics behavior.

Game physics implement collision detection systems for determining the intersection of two or more objects, which in a discrete system are often solved using very simple rules. However, such system ignores what happens between the previous and current steps, as some collisions might not be detected. In this case we use an expensive technique that attempt to find when two bodies collide between simulation steps, that is a continuous collision detection system. In order to optimize the collision detection process, we generally split it in two phases: broad phase and narrow phase. The broad phase limits the number of pairs that need to be checked for collision by sorting the bounding volume of each body. Bounding volumes are simple geometrical approximation that encapsulates an object for fast intersection calculations. This may be a bounding box, sphere, or convex hull. When the bounding volumes of two bodies overlaps, they are sent to the narrow phase to test their specific shapes, usually concave or convex, by a more precise and time-consuming algorithm. The convex meshes are used to improve the physics performance as they have properties that allow doing maths efficiently in physics system. The convex geometry must be completely closed and have no holes in it.

During this phase, if any intersection is detected between collision meshes, the collision system calculates the time of impact (TOI), computes the contact points and reports the set of intersecting points (contact manifold) that will be used to solve the collisions. Aside of reporting collision events, any collision system should be able to handle ghost triggers, support collision groups, and perform raycasting and shapecasting. In ray casting, it is traced an invisible line between two points in the game world, and the process will return collision information from objects that have been hit along the way. If we want more accurate collision information, we use shape casting which performs a more expensive calculations to check collision from a straight line using a geometrical shape. A ghost trigger is a volume with no collision response that any game can use to detect which dynamic objects entry and exit the area. A collision group allows to classify objects that can collide or not with each other’s. It also optimizes the simulation as we are grouping objects which can potentially collide against each other, and therefore reducing the geometry checking overhead.

Game physics use the Newtonian physics model to simulate the motion of physical objects within the environment. The foundation of dynamics is concerned with the study of forces and their effects on motion, that is, how the forces acting on the bodies affect the linear and rotational properties of the physical bodies in the simulation, and how it responds to collisions with other physical bodies. Any game physics engine use the dynamics of a rigid body system which is described by the laws of kinematics, specifically the application of Newton's second law kinetics. The solution of these equations of motion provides a description of the position, the velocity and the acceleration of the individual components of the system and overall the system itself, as a function of time. The assumption that the bodies are rigid, which means that they do not deform under the action of applied forces, improves the simulation performance as it simplifies the analysis of the dynamics of solids.

Physical materials are used to define the response of a physical object when interacting dynamically with the world. After collision, the reaction depends on both properties; friction or resistance of the object that produce movement, and bounciness of the object. They are respectively known as restitution and friction coefficients which are usually expressed in a positive floating-point number. Restitution describes how bouncy is an object, static friction is used when an object is at rest on a surface, and dynamic friction is used when an object is in relative motion. The engine physics systems let us specify these coefficients on a material-by-material basis, which isn’t exactly the most accurate approach. The values can be found in the following file /Assets/Config/physics.xml:


```xml
<PhysicsMaterials>
   <PlayDough restitution="0.05" friction="0.9"/>
   <Normal restitution="0.25" friction="0.5"/>
   <Custome restitution="0.95" friction="0.7"/>
   <Bouncy restitution = "0.95" friction = "0.5"/>
   <Slippery restitution = "0.25" friction = "0.0"/>
</PhysicsMaterials>
```

We also define the density table, a measure of an object’s mass per unit of volume usually called specific gravity. They can easily be saved in an XML file, allowing the game objects to be described with something other than a number:

```xml
<DensityTable>
   <!-- custome -->
   <soft>0.004</soft>
   <heavy>50.000</heavy>
   <!--  specific gravity (these numbers are easier to find) -->
   <air>0.0013</air>
   <water>1.000</water>
</DensityTable>
```

Collision shapes determines the collision geometry of the object. The primitive shapes are best in terms of memory and performance but do not necessarily reflect the actual shape of the object as they are calculated based on the object’s bounding box. The most common primitive shapes are box, sphere and capsule. A more complex geometry is the mesh-based shapes which are accurate representation of the object but computationally expensive.
The engine provides an abstraction class that any 3rd Party Physics SDK can implement. Currently we have implemented the physics interface making use of Bullet Physics and PhysX external libraries which have been successfully integrated and tested in QuakeAI game.