**_Bullet Physics_** is a professional open source collision detection, rigid body and soft body dynamics library written in portable C++. The main task of the physics engine is to perform discrete and continuous collision detection including ray and convex sweep test. Collision shapes include concave and convex meshes and all basic primitives. The physics library also resolves collisions and other constraints, as well as providing the updated world transform for all the objects.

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
void BulletPhysics::AddShape(std::shared_ptr<Actor> pGameActor, btCollisionShape* shape, float mass, const std::string& physicMaterial)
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