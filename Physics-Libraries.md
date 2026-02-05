### Bullet Physics ### 

**_Bullet Physics_** is an open source collision detection, rigid body and soft body dynamics library written in portable C++. The main task of the physics engine is to perform discrete and continuous collision detection including ray and convex sweep test. Collision shapes include concave and convex meshes and all basic primitives. The physics library also resolves collisions and other constraints, as well as providing the updated world transform for all the objects.

```cpp
class BulletPhysics : public BaseGamePhysic
{
	btDiscreteDynamicsWorld*		mDynamicsWorld;
	btBroadphaseInterface*			mBroadphase;
	btCollisionDispatcher*			mDispatcher;
	btConstraintSolver*			mSolver;
	btDefaultCollisionConfiguration*	mCollisionConfiguration;
	BulletDebugDrawer*			mDebugDrawer;
```

The most important component managed by Bullet is the btDynamicsWorld object. This object encapsulates the physics world and performs its simulation in discrete time stepping. It provides the main interface point to Bullet’s internal physics system that offers methods for setting the strength of the world gravity, manages motion constraints, objects and forces during the simulation and handles other components. One of those components is btBroadphaseInterface which Bullet creates for detecting collisions between pairs of bounding boxes in a scene. This phase is fast but inaccurate, using simple axis-aligned bounding boxes as placeholders for actual collision geometry. Once a possible collision has passed this test, it is sent to the narrow phase and dealt by the btCollisionDispatcher. The collision dispatcher handles very accurate collision detection of objects which have been passed by the broad phase. It finds the appropriate algorithm from a repository of intersection algorithms which are used for testing pairs of convex and concave shapes. Once the collisions are detected, this class is used for dispatching the collision pairs so they can be handled by other systems. The btDefaultCollisionConfiguration is a helper used internally for managing the allocation of memory for collision objects and for collision detection algorithms. The creation of the constraint solver btConstraintSolver relates to rigid body dynamics and is used for ensuring that all bodies in a scene are affected accurately by the scene’s pervading motions, collisions, and forces. It is also in part responsible for ensuring that objects behave appropriately, acting and responding according to physical laws. 

```cpp
void BulletPhysics::RenderDiagnostics()
{
	mDynamicsWorld->debugDrawWorld();

	mDebugDrawer->Render();
	mDebugDrawer->Clear();
}
```

The last object created is BulletDebugDrawer, which actually handles debugging tasks for the game engine. BulletDebugDrawer inherits from Bullets DebugDraw class and implements the drawing routines using the renderer system. The easiest way for debugging physics is to draw physics data as visible geometry which is carried out by the RenderDiagnostics() in the main loop. Before rendering diagnostics, it is important to setup some BulletDebugDrawer options in order to make visible rendering collision shapes, contact points, and contact normals. Collision hulls show up as wireframes around the objects, contact points and normals are drawn as lines, and forces are drawn as lines of different lengths in the direction of the force. There is also a reporting log system to inform any physics error through messages.

The physics subsystem initialization does the following tasks; Initializes the btDynamicsWorld and components’ members. Creates the internal tick callback, which is used to send collision events. Loads the physics materials and density tables using data driven XML file. These data structures are accompanied by some helper functions, LookupSpecificGravity and LookupMaterialData, which return data for matching a name with the density, restitution or friction value, respectively. It set up Bullet initialization parameters, read rendering options for customizing the BulletDebugDrawer class, and set the internal callback which is called once every internal time step for dispatching collision events.  

The shutting down process consists on cleaning up all of the btRigidBody objects that have been allocated and added to the physics system, and delete the physics system components.

```cpp
void GameLogic::OnUpdate(float time, float elapsedTime)
{
   if(mPhysics && !mIsProxy)
   {
       mPhysics->OnUpdate(elapsedTime / 1000.f);
       mPhysics->SyncVisibleScene();
   }
}
```

The physics stepSimulation method updates the simulation over 'timeStep', in seconds, which we pass through the GameLogic OnUpdate function. By default, Bullet uses an internal fixed timestep of 60 Hertz and if the time frequency is larger, it will subdivide the timestep in constant substeps. This is very important because it maintains the system stability by ticking the real-time simulation multiple times up to a maximum number of substeps. The trade-off is that this operation is very expensive and we can always disable it as long as we can keep the game timestep stable. After starting the simulation, Bullet automatically calls an “internal callback” once every internal time step. This callback is specified in the initialization function as BulletInternalTickCallback and dispatches collision events. First it collects all of the collision pairs from the physics system. A collision pair is any two objects whose physics shapes overlap in the physics world. The algorithm finds all the pairs of objects that are touching each other in the current tick. Next, it compares the collision pairs with the previous tick’s collision pairs. If there are any new ones, then an event is sent indicating that the two objects came into contact with one another. If there are any pairs that existed in the previous tick but no longer exist, an event is sent to tell the game system that the objects separated from each other. The final step that this internal tick callback does is to store a list of collision pairs which will be use to compare collision pairs during the next tick.

The other method called in the GameLogic OnUpdate function is the SyncVisibleScene which is responsible for iterating through all the physics objects, check for any object motion state changes and send the appropriate event for the game system to update the graphics object transform matrices with new location and orientation. In Bullet, each physics actor has a btMotionState that is used to communicate position and orientation changes back to the game engine. The class ActorMotionState converts the Bullet’s transform matrices to the engine internal transform matrices. 
When the physics system detects differences between the actor’s motion state and the actor TransformComponent, it sends a data synchronization event to any game system that cares about the object transform. Bullet physics uses a physics system-specific vector class, btvec, and a transform matrix, btTransform. It is quite normal for a physics system to have its own data structures or classes for common fundamental mathematics: vectors, matrices, and so on. Notice that while the position and orientation of a physics object are related to the visual position and orientation, they aren’t necessarily the same. The position of an object in the physical world is always the center of mass, and that might not be the center point of the visible geometry. Therefore, the delegated function responsible for overwriting the actor’s transform will apply the transformation to get the correct position and orientation of the visible geometry from the orientation and position of the physics object.

```cpp
void Scene::SyncActorDelegate(BaseEventDataPtr pEventData)
{
	Vector4<float> actorPosOffset = HLift(pPhysicComponent->GetPositionOffset(), 0.f);
	Vector3<float> actorTranslation = pNode->GetRelativeTransform().GetTranslation();
	Matrix4x4<float> actorRotation = pNode->GetRelativeTransform().GetRotation();
#if defined(GE_USE_MAT_VEC)
	actorTranslation -= HProject(actorRotation * actorPosOffset);
#else
	actorTranslation -= HProject(actorPosOffset * actorRotation);
#endif
	pNode->GetRelativeTransform().SetTranslation(actorTranslation);
}
```

Bullet represents all dynamic and fixed physical bodies with the btRigidBody class. The Bullet Physics library draws a distinction between a rigid body and a collision shape; the former refers to the actual object in the scene with its own position, scale, and orientation, and the latter refers to the bounding volume associated with that object. This volume will be used by Bullet when testing for collisions. A separation is made between a collision shape and a rigid body since all rigid bodies in the scene will have a unique position, scale, and orientation, but many of those bodies will share the same collision shape, being sufficiently similar in form and size. A collision shape is encapsulated in the btCollisionShape class which can be of different primitive types such as, btSphereShape, btCapsuleShape btBoxShape, etc... It is preferable to represent static environment with btConvexHullShape as its properties are optimal for collision detection. Otherwise the btBvhTriangleMeshShape is used for concave geometry on the level. The collision shape, its motion state and other properties which we show in the following code create a unique rigid body in the scene. 

```cpp
void BulletPhysics::AddShape(std::shared_ptr<Actor> pGameActor, btCollisionShape* shape, 
    float mass, const std::string& physicMaterial)
{
   Transform transform;
   std::shared_ptr<TransformComponent> pTransformComponent = 
      pGameActor>GetComponent<TransformComponent>(TransformComponent::Name).lock();
   LogAssert(pTransformComponent, "no transform");
   if (pTransformComponent)transform = pTransformComponent->GetTransform();
   else return;

   ActorMotionState * const motionState = new ActorMotionState(transform);
   btRigidBody::btRigidBodyConstructionInfo rbInfo( 
   mass, motionState, shape, localInertia );
   rbInfo.m_restitution = material.mRestitution;
   rbInfo.m_friction    = material.mFriction;
   btRigidBody* const body = new btRigidBody(rbInfo);
   mDynamicsWorld->addRigidBody( body );
}
```

The ActorMotionState is initialized with the actor’s TransformComponent and encapsulates the world transform matrix for each unique and moveable rigid body in the scene. Bullet will internally update and apply transforms to this matrix on each step of the simulation. It can be accessed and modified using two interface methods: getWorldTransform and setWorldTransform. 



**_PhysX_** is an open source C++ physics library for representing three dimensional worlds made of discrete entities named actors which can in turn be composed of multiple shapes. Actors can either be static, be moved around by the user, or be moved by PhysX according to the laws of classical mechanics. PhysX dynamics simulation capability includes support for collision, joints and actuation using maximal and/or reduced coordinates. Furthermore, the world may be queried by the user using a number of different tools ranging from simple ray-casts to sweep and overlap tests.

PhysX is designed to be robust, high performance, scalable, portable, as well as easy to integrate and use. These capabilities make PhysX suitable as a foundation technology for game engines and other real time simulation systems.

```cpp
class PhysX : public BaseGamePhysic
{
	PxDefaultAllocator mAllocator;
	PxDefaultErrorCallback mErrorCallback;
	PxFoundation* mFoundation = NULL;
	PxPhysics* mPhysicsSystem = NULL;
	PxDefaultCpuDispatcher* mDispatcher = NULL;
	PxScene* mScene = NULL;
	PxControllerManager* mControllerManager = NULL;
	PxMaterial* mMaterial = NULL;
	PxPvd* mPvd = NULL;
	PhysXDebugDrawer* mDebugDrawer = NULL;
```

The first step in using the PhysX SDK is the initialization of the global objects that we have shown above. These objects can be released when PhysX is no longer needed to free resources. Every PhysX module requires a PxFoundation instance to be available for memory management, the allocator callback and error callback which are specific to the application, but PhysX provides default implementations that make it easy to get started. With that we can create the top-level PxPhysics object which is the main factory for shapes, materials, scenes and actors. 

The PxScene object advances the physics simulation via simulate and fetch results. The internal physics pipeline is described in different stages which are parallelized via tasks/islands where possible (e.g. broadphase pairs, solver islands). The simulation requires a timestep (dt) for integration/solver accuracy. The first pre-simulation step is applying forces/torques, for example addForce() or setGravity(). Afterward, the simulation performs the broadphase step for collision detection and generation of potential overlapping pairs via AABB tests. This stage is highly parallel performing fast collision geometry operations and outputs generated pairs to narrowphase. The next step is applying a pair filtering which can be customized in an external function in order to discard unwanted pairs. In the narrowphase step, it is generated manifolds or exact contact points on the filtered pairs collision objects and only overlap events for triggers. The constraint solver is prepared in the internal advance() call, which projects rigid bodies to “solver bodies”; integrate forces/gravity to target velocities, handle kinematics and deals with continuous collision detection (CCD) if enabled.  When continuous collision detection (CCD) is turned on, the affected rigid bodies will not go through other objects at high velocities (a problem also known as tunnelling). CCD only activates between shapes whose relative speeds are above the sum of their respective CCD velocity thresholds. Applying CCD on all bodies in a scene should be relatively efficient but it will have some performance impact even when all the objects in the scene are moving relatively slowly. The constraint solving step involves an iterative solver to resolve contacts/joints, velocities (friction/bounce), and positions over deltaTime (dt). Finally, the external call fetchResults block and wait for tasks to be completed, copy results, for example, transforms and velocities, and fire events such as onContact or onTrigger.

```cpp
void PhysX::RenderDiagnostics()
{
   mDebugDrawer->Render();
}

PhysXDebugDrawer::PhysXDebugDrawer(PxScene* scene) : mScene(scene)
{
   mScene->setVisualizationParameter(PxVisualizationParameter::eSCALE, 1.0f);
   mScene->setVisualizationParameter(PxVisualizationParameter::eACTOR_AXES, 1.0f);
   mScene->setVisualizationParameter(PxVisualizationParameter::eCOLLISION_SHAPES, 1.0f);
}
```

The PhysXDebugDrawer object integrates visual debug information directly into the application’s view for debugging purposes. PhysX provides an interface to extract visual debug information as a set of basic rendering primitives, that is, points, lines, triangles and text. These primitives can then be rendered and overlayed with the drawing routines of  the renderer system. The easiest way for debugging physics is to draw physics data as visible geometry which is carried out by the RenderDiagnostics() in the main loop. Before rendering diagnostics, it is important to setup some PhysXDebugDrawer visualization parameters in order to make visible rendering collision shapes. Furthermore, for some objects, visualization must be enabled explicitly on the corresponding object instances too, for example, PxShapeFlag::eVISUALIZATION.

The physics subsystem initialization does the following tasks; Initializes the global objects and components’ members. Assign the callbacks for simulation filtering and collision detection, it enables continuous collision detection (CCD) and loads the physics materials and density tables using data driven XML file. These data structures are accompanied by some helper functions, LookupSpecificGravity and LookupMaterialData, which return data for matching a name with the density, restitution or friction value, respectively. It initializes the debug drawer and reads rendering options for customizing the PhysXDebugDrawer class, and set the internal callback which is called once every internal time step for dispatching collision events. 

The shutting down process consists on cleaning up all of the objects that have been allocated and added to the physics system, and delete the physics system components.

```cpp
void PhysX::OnUpdate( float const deltaSeconds )
{
    // Accumulate dt (e.g., fixed 1/60s stepper)
    mScene->simulate(deltaSeconds); // Queue async tasks
    // Simulation runs in background threads
    mScene->fetchResults(true);
}
```

The simulate method advances the world forward in time 'deltaSeconds'. If we wanted to advance physics in fixed timesteps we would have to implement a time accumulator and call the simulate method once is reached the desired time step. Usually, 60 Hertz is required for the human eye to perceive animated motion as smooth and realistic simulation of physical scenes. The simulation finishes and returns the results by calling the fetchResults method. The true parameter indicates that the simulation should block until it is finished, so that in return the results are guaranteed to be available. When fetchResults complete, any simulation event callback functions that you defined will also be called. Until fetchResults method returns, the results of the current simulation step are not available. It is not allowed to add, remove or modify scene objects while the simulation is running.

PhysX callbacks allow any application to listen to events and react as required. To listen to any of these events we have subclassed PxSimulationEventCallback only for the onContact and OnTrigger collision events which can be registered per scene. 

The other method called, in the GameLogic OnUpdate function, is the SyncVisibleScene which is responsible for iterating through all the physics objects, checking for any object motion state changes and sending the appropriate event for the game system to update the graphics object transform matrices with new location and orientation. In PhysX, each physics actor has a transform that is used to communicate position and orientation changes back to the game engine. For that, it is needed to be converted from physx transform matrices to the engine internal transform matrices. When the physics system detects differences between the actor’s motion state and the actor TransformComponent, it sends a data synchronization event to any game system that cares about the object transform. Notice that while the position and orientation of a physics object are related to the visual position and orientation, they aren’t necessarily the same. The position of an object in the physical world is always the center of mass, and that might not be the center point of the visible geometry. Therefore, the delegated function responsible for overwriting the actor’s transform will apply the transformation to get the correct position and orientation of the visible geometry from the orientation and position of the physics object.

```cpp
void Scene::SyncActorDelegate(BaseEventDataPtr pEventData)
{
	Vector4<float> actorPosOffset = HLift(pPhysicComponent->GetPositionOffset(), 0.f);
	Vector3<float> actorTranslation = pNode->GetRelativeTransform().GetTranslation();
	Matrix4x4<float> actorRotation = pNode->GetRelativeTransform().GetRotation();
#if defined(GE_USE_MAT_VEC)
	actorTranslation -= HProject(actorRotation * actorPosOffset);
#else
	actorTranslation -= HProject(actorPosOffset * actorRotation);
#endif
	pNode->GetRelativeTransform().SetTranslation(actorTranslation);
}
```

Geometries are used to build shapes for rigid bodies, as collision triggers, and as volumes in PhysX’ scene query system. PhysX also provides standalone functions for testing intersection between geometries, raycasting against them, and sweeping one geometry against another. Geometries are value types, and inherit from a common base class, PxGeometry. Each geometry class defines a volume or surface with a fixed position and orientation. A transform specifies the frame in which the geometry is interpreted. For plane and capsule geometry types PhysX provides helper functions to construct these transforms from common alternative representations. Geometries fall into two classes; Primitives (such as box, sphere, capsule, plane) where the geometry object contains all of the data. Meshes (such convex and triangle meshes), where the geometry object contains a pointer to a much larger object. You can use these objects with different scales in each PxGeometry type which references them. The larger objects must be created using a cooking process, described for each type below. When passed into and out of the SDK for use as simulation geometry, the geometry is copied into and out of a PxShape class.

```cpp
void PhysX::AddShape(std::shared_ptr<Actor> pGameActor, PxGeometry& geometry,
	float mass, const std::string& physicMaterial)
{
   std::shared_ptr<TransformComponent> pTransformComponent = 
       pGameActor>GetComponent<TransformComponent>(TransformComponent::Name).lock();
   LogAssert(pTransformComponent, "no transform");

   // lookup the material
   MaterialData material(LookupMaterialData(physicMaterial));
   // Create the material
   PxMaterial* materialPtr = mPhysicsSystem->createMaterial(
      material.mFriction, material.mFriction, material.mRestitution);

   // create the collision body, which specifies the shape of the object
   PxShape* shape=mPhysicsSystem->createShape(geometry, *materialPtr, true);
   PX_ASSERT(shape);
   shape->setSimulationFilterData(PxFilterData(
		GROUP_DYNAMIC_OBJECTS,
		GROUP_ENVIRONMENT | GROUP_DYNAMIC_OBJECTS,
		0, 0));
   // Attach the shape to your actor
   PxRigidDynamic* rigidDynamic =       
	mPhysicsSystem>createRigidDynamic(TransformToPxTransform(transform));
   rigidDynamic->attachShape(*shape);
   mScene->addActor(*rigidDynamic);
   // Release the shape reference (actor now owns it)
   shape->release();
   // add it to the collection to be checked for changes in SyncVisibleScene
   mActorIdToCollisionObject[actorID] = rigidDynamic;
   mCollisionObjectToActorId[rigidDynamic] = actorID;
}
```
