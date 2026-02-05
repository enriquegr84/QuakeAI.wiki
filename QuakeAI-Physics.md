In this section, we will describe physics aspects of the implemented QuakeAI mod and compare it with the original Quake3 Arena. The idTech3 engine uses a tightly coupled system of BSP-based geometry which is compiled into bsp files, known as Binary Space Partitioning. BSP are precomputed trees that were used for optimizing the rendering and collisions. It basically divides the map in real-time for rapid visibility determination and collision detection. From this file we can extract two kind of surfaces:

- Brush-Based Meshes: The world is constructed using convex polygonal brushes. A brush is a solid convex shape defined by planes which are the fundamental building blocks of Quake maps. Aside from world geometry, there are also triggers and volumes (water, lava, slime) defined as brushes.
- Bezier Patch Meshes: The engine supports curved surfaces (patches) which are tessellated geometries visualized as smooth curves and constructed using triangle meshes. The trade-off for having smoother surfaces is that it requires more computational processing than convex geometry.

As we know, the integrated physics libraries in the game engine have already implemented convex and triangle meshes. We only need to load the entire .bsp file map into the physics system without the need of using the BSP tree optimizations as the physics libraries will handle it internally. In the next video, we have a camera flying over the map and displaying the physics geometry wireframe so we can easily identify convex and curved surfaces.

<img width="886" height="543" alt="image" src="https://github.com/user-attachments/assets/1f30aba2-4dcd-4d37-bad8-c886bd403905" />

https://youtu.be/nx_iYc7g59g

We need to be aware that the way in which character controllers interact with the map geometry differs from each physics system. In order to have an appropriate collision detection and response for each physics manager, we had to specify individually which parts of the geometry can be included (either convex or patch) or ignored.

```xml
<Actor type="Map" resource="actors\quake\maps\bloodrun.xml">
   <PhysicsComponent>
	<Shape>BSP</Shape>
	<Density>Infinite</Density>
	<PhysicsMaterial>Normal</PhysicsMaterial>
	<Mesh>art\quake\games\bloodrun\bloodrun.bsp</Mesh>
        <ConvexSurface>30,31,32,33… </ConvexSurface>
        <IgnoreBSPSurface>26,27,28… </IgnoreBSPSurface>
        <IgnorePhysSurface>56,57,58… </IgnorePhysSurface>
    </PhysicsComponent>
```

As we can see in the following video, we found issues for both Physics libraries that required us to ignore specifics triangle meshes; for Bullet Physics we spotted an issue with the character controller in the jumppad, and for PhysX we can see that the character controller can jump over narrow places on the walls when it shouldn’t. We managed to handle the Bullet Physics issue by adding the jumppad curved surfaces in the ignore list, but that solution can’t be applied for the PhysX issue.

<img width="886" height="547" alt="image" src="https://github.com/user-attachments/assets/995724fd-3ea8-4bac-91c4-2713ab436de7" />

 https://youtu.be/eHT-VyyKS-Q

Everything dynamic in the game world is an entity. Entities are defined in the map file and instantiated at runtime. They have the following properties: Type which defines its behavior. Origin and orientation where they dynamically spawn. Collisions model with no rotation, otherwise known as Axis-Aligned Bounding box (AABB) which are used for simplifying collision tests. Any entity can be divided into two categories: 

- Solid Entities: Dynamic, brush-based objects like teleports and jumppads that move or interact based on player proximity.
- Point Entities: Static models with small AABB collision shapes used for pickups such as weapons, armor, health, ammo, etc…

Pickups are essential for survival and gain advantage in the game. They are static trigger types of entities which can be detected but don’t have any collision. They have a respawn time and they can be seen floating and rotating in the same place. 

- Armor: Armor Shard(+5) Yellow Armor (+50) and Heavy Red Armor (+100) absorb 2/3 of incoming damage.
- Health: Small (+5), Medium(+25), Large(+50) packs and Megahealth (+100).
- Ammo: Shells for Shotgun, Bullets for Machine Gun, Grenades for Grenade Launcher, Cells for Plasma Gun, Lightning for Lightning Gun, Rockets for Rocket Launcher, Slugs for Railgun.

We can find all the entities’ information around the world in the same .bsp map file which is loaded in the LoadActors function from the QuakeLogic class. As you can see in the geometry wireframe video, all the pickups items are wrapped with box triggers which only detect collisions, the environmental entities such as jumppads and teleports are also triggers which have their own convex shape. In PhysX we have disabled collision detection for the jumpad because low height geometry in that physics library is unreliable for collision detection. Instead, in the OnUpdate function from the QuakePhysX class we check manually that the character controllers gets in contact with the jumppad.

```cpp
std::shared_ptr<PhysicComponent> pPhysicComponent(
    pActor->GetComponent<PhysicComponent>(PhysicComponent::Name).lock());
if (pPhysicComponent)
{
    std::shared_ptr<BaseGamePhysic> gamePhysics = GetGamePhysics();
    gamePhysics->AddConvexVertices(planes.data(), (int)planes.size(), scale, pActor, 
        pPhysicComponent->GetDensity(), pPhysicComponent->GetMaterial());

#if defined(PHYSX) && defined(_WIN64)					
    if (className == "trigger_push")
         gamePhysics->SetCollisionFlags(pActor->GetId(), false);
#endif
```

Players can interact with any of the entities around the world in different ways, for example, touching triggers will teleport them or move up to another place. Picking up items for increasing their status or upgrading the inventory. Firing weapons for inflicting damage to the opponent, self-inflict in case of splash damage, or receive damage from the opponent via hitscan or projectiles. All players spawn with a Gaunlet (melee) and a Machine Gun and the rest of the weapons can be found along the map as pickups. They can be categorized into two types: 

- Hitscan (Instant Hit): There is no travel time or collision shape, only point traces that can cause immediate damage by just aiming and shooting; Railgun (high damage, long reload), Shotgun (close-range spread), Machine Gun (burst spread) and Lightning Gun (continuous electric beam).
- Projectile (Travel Time): Spawned entity with AABB collision shapes and initial speed that causes explosion upon collision as well as knockback effects; Rocket Launcher (no gravity/bounce, splash damage), Plasma Gun (rapid bolts, no gravity/bounce, splash damage), and Grenade Launcher (bouncing explosives, splash damage).

In the next video, we show how each different type of weapon works and how the players react after receiving the impact of the bullets or projectiles. Unlike Quake3 Arena, hitscan weapons in our game mode don’t have any knockback effect on the opponent which remains still in the same place bleeding from the attack. However, we can see that the plasma gun and rocket launcher pushes the opponent slightly backward, sometimes it even makes the character jump upward which is undesirable. Notice that projectiles from Rocket Launcher and Plasma Gun are not affected by gravity and move with constant speed to the aimed target. However, the Grenade Launcher has an initial acceleration which is affected by the gravity and that is why we can see a parabolic trajectory of the projectile, even when it is bouncing on the floor. 

<img width="885" height="544" alt="image" src="https://github.com/user-attachments/assets/12decdb7-e4d8-462a-8e35-9888a7f7b27c" />

https://youtu.be/2YEigjdS6WU

In QuakeAI is very hard to hit other players with any hitscan weapon even when the opponent stands still. An initial idea to improve the hit rate is to take as shooting target coordinate any point from a limited radius of the crosshair which is closer to the opponent center position. We can also see in the video, that we need to work on the camera positioning when the player is very close to a wall, check that the view of the camera is not obstructed by the wall and if so, find a better spot such as the players head. Likewise, when the player is looking downward, we need to place the camera in a better spot for viewing the scene. Another observation is that in Bullet Physics when two players are shooting to each other very close, the bullets tunnels them without getting hit. That is a crucial issue which doesn’t happen with PhysX.

<img width="886" height="563" alt="image" src="https://github.com/user-attachments/assets/f54e2883-8e4f-4c69-9f58-3c2817a7678e" />

https://youtu.be/E2LwFS1K7cY

Quake3 physics are deterministic, discrete, and player-centric. It is designed based on a combination of kinematic and dynamic physics to simulate the movement of a shooter character in a 3D environment. The idTech3 engine prioritizes consistency, performance, and precise player control over realism. The geometry and physics systems are inseparable: BSP geometry directly shapes player movement, making map design a critical component of gameplay. In summary, their goal was to create fast-paced and dynamic responsive character controllers which improve the gameplay experience, allowing them to navigate through the map, perform dynamic tactical moves for attacking and dodging, while interacting with the environment. In contrast, QuakeAI implements a simple third-person shooter character controller which comes from both physics libraries, Bullet Physics and PhysX. The libraries conveniently provide a character controller that perform basic movements such as running and jumping in very linear and predictable way (i.e. maintain same speed on steeper surfaces). Of course, that can be customized to behave differently but we kept as it is since our priority is to facilitate the AI development and not the gameplay experience. Some of the key features of the character controller physics include:

- QuakeAI characters use capsule shapes for physics collision and detection, instead of AABB collision shape used in Quake3. The player state contains properties such as position, velocity, action type (jumping, running, standing on ground, etc…) and view angles.
- Step height: the character can step up onto surfaces that are up to a certain height, allowing them to climb over obstacles. They do perform very well for both physics libraries when the character is moving on the ground. But on air, we can appreciate that in Bullet Physics is harder to jump over other areas even with more upward force than in PhysX. In the video we can see why PhysX has more appealing and reliable jumps since they don’t elevate so height for reaching out any area.
- Slope limit: in Quake3 the character can walk on surfaces that are inclined up to a certain angle, but will slide down steeper surfaces. That is another important difference that we can see in QuakeAI physics since the character controllers always move at the same speed, even when there are staircases or slopes, and they also do not slide down on steeper surfaces. This makes the behavior much simpler and easy for creating AI models.
- Friction: Quake3 the character's movement is affected by friction, so they will slow down on slippery surfaces and come to a stop on rough surfaces. In QuakeAI, we haven’t yet encountered any different surface conditions, just regular one.
- Gravity: the character is affected by gravity, so they will fall if they are not standing on a solid surface. That is common to all games with the difference that in QuakeAI we don’t have fall damage.
- Acceleration based on wish direction/speed which is added to the current speed projection. This applies to ground movement as well as air movement for Quake3. As we have mentioned before, QuakeAI always maintains the same velocity on ground, and on air is only affected by the gravity.
- Jumping only occurs when the player is on ground and jump button is pressed. As results, it is added a fixed upward velocity which immediately transitions the player to air movement. In Quake3 there are a variety of jumping mechanics such as strafe jumping, rocket jumping, circle jumping, etc… which boost significantly the distance and speed. However, in QuakeAI we only have regular and predictable jumps
- Each frame the character controllers executes the movement pipeline; read input, apply forces (friction, gravity), perform collision detection and response, the character's collision shape is used to detect collisions with the environment, i.e. they will not pass through solid objects. Finally update position and velocity.

<img width="885" height="542" alt="image" src="https://github.com/user-attachments/assets/67c1f00a-ebae-43fa-9280-72c8a89874ee" />

https://youtu.be/H3e0jWAKI5A

To test the physics system, we have developed an AI agent capable of traversing randomly through the map. The class QuakeAIView which is the AI GameView implementation for NPCs has three methods to determine the direction in which is heading; stationary, smooth movement and cliff control. Since the bot doesn’t have any information about the environment, these methods make use of the physics system to know about any potential obstacle or collision in the direction the player is facing, whether ray casting for cliff control or shape casting for body movement.
- Stationary. If our position hasn’t changed after some time, we will make the AI player turn abruptly to other random direction.

<img width="737" height="327" alt="image" src="https://github.com/user-attachments/assets/38079565-0762-4651-975c-94f71de0ac01" />

We only need the player position and rotation in order to know if there is any obstacle close to the direction we are moving. If the physics system detects a collision close enough to our player position and we have been under a specific collision distance for a short while then we decide that the AI player is stuck and therefore, we will make the AI player turn abruptly to any random direction.

```cpp
   ActorId actorId = GameLogic::Get()->GetGamePhysics()->ConvexSweep(
	mPlayerId, start, end, collision, collisionNormal);
   if (Length(collision - position) < 50.f)
   {
      mStationaryTime += deltaMs;
      if (mStationaryTime > 100)
      {
	  //Choose randomly which way too look for obstacles
	  int sign = Randomizer::Rand() % 2 ? 1 : -1;
	  mYaw += 130.f * sign;
      }
   }
   else mStationaryTime = 0;
```

- Smooth movement. In order to achieve realistic movements, we move the character randomly along the map and turning it smoothly to avoid obstacles or cliff. 

<img width="767" height="344" alt="image" src="https://github.com/user-attachments/assets/2313f5da-8260-4a2c-9545-1af0dba09957" />

When we are facing a close obstacle, we need to look both sides and determine in which one we are moving forward. First, we choose randomly one way to look for an obstacle, either right or left. Next, we will turn smoothly up to 90 degrees, and for each angle we will check for collisions until we meet an angle which is far enough from the minimum collision distance. If we have met any angle that surpass the minimum collision threshold, then that will be the new direction to move forward. Otherwise, we will look for an obstacle in the other direction.

```cpp
   int sign = Randomizer::Rand() % 2 ? 1 : -1;
   for (int angle = 1; angle <= 90; angle++)
   {
	rotation = Rotation<4, float>(
		AxisAngle<4, float>(Vector4<float>::Unit(YAW),
		(mYaw + angle * sign) * (float)GE_C_DEG_TO_RAD));

	atWorld = Vector4<float>::Unit(PITCH); // forward vector
	atWorld = rotation * atWorld;

	start.SetRotation(rotation);
	end.SetRotation(rotation);
	end.SetTranslation(mAbsoluteTransform.GetTranslationW1() + 
		atWorld * 500.f + scale[YAW] * Vector4<float>::Unit(YAW));

	collision = end.GetTranslation();
	actorId = GameLogic::Get()->GetGamePhysics()->ConvexSweep(
		mPlayerId, start, end, collision, collisionNormal);
	if (Length(collision - position) > 80.f)
	{
		mOrientation = Randomizer::Rand() % 2 ? 1 : -1;
		mYaw += angle * sign;
		return;
        }
   }
```

As we are getting close to an obstacle, it is appreciated the smoothness in its movement as the bot turns slowly until it finds a way out. It is worth noting that although we have taken randomly any direction for avoiding an obstacle, the bot keeps turning the same direction for that obstacle. This is due to as we are turning in any direction away from the obstacle, it gets harder to the other direction finding an angle which can surpass the minimum collision threshold.

<img width="710" height="304" alt="image" src="https://github.com/user-attachments/assets/2a869bd8-1db5-444d-a9ac-f1aa2871359e" />

If after detecting any obstacle we couldn’t find any way out, then we let the stationary method to handle the situation. In case we haven’t detected any obstacle then we will simply move forward with a slight deviation of the current trajectory.

- Cliff. How can we be sure that we are heading to a cliff? This question is very tricky because we don’t have any information about the map and we can only rely on the physics system to find out what is beneath the player by using raycasting. In order to solve the problem, we have determined empirically the angle of the ray inclination and the collision distance below the floor. The angle of inclination has been set to a value slightly ahead of looking completely down, so we can look what is ahead but not so far away to not overlook anything. The collision distance has been set to a distance higher enough that it could be considered a steep slope and not just a stair or an inclined surface.

```cpp
   Matrix4x4<float> rotation = Rotation<4, float>(
	AxisAngle<4, float>(Vector4<float>::Unit(YAW), mYaw * (float)GE_C_DEG_TO_RAD));

   Vector4<float> atWorld = Vector4<float>::Unit(PITCH); // forward vector
   atWorld = rotation * atWorld;

   Vector3<float> position = HProject(
	mAbsoluteTransform.GetTranslationW1() + atWorld * 10.f);

   Transform start;
   start.SetRotation(rotation);
   start.SetTranslation(position);
   Transform end;
   end.SetRotation(rotation);
   end.SetTranslation(mAbsoluteTransform.GetTranslationW1() + 
	atWorld * 10.f - Vector4<float>::Unit(YAW) * 300.f);

   Vector3<float> collision, collisionNormal;
   collision = end.GetTranslation();
   ActorId actorId = GameLogic::Get()->GetGamePhysics()->CastRay(
	start.GetTranslation(), end.GetTranslation(), collision, collisionNormal);
   //Check whether we are close to a cliff
   if (abs(collision[2] - position[2]) > 60.f)
```

Once we have detected that we are heading to a cliff, we need the AI agent to make a realistic turn and avoid falling off. In the implementation, we have applied the same solution of the movement smoothness with the difference that for each angle we cast a ray to detect the cliff threshold, and that we have set conveniently a wider view angle range. As expected, the bot turns smoothly while avoiding to fall off the cliff. The only exception is when the bot needs to turn abruptly because it is at the corner of the cliff.

<img width="734" height="294" alt="image" src="https://github.com/user-attachments/assets/3bdb1385-3eed-44bb-8bfb-4ce73815efbd" />

As result, we will show in the next video an AI agent capable of traversing the map randomly, turning smoothly every time it faces walls ors cliffs. Sometimes it turns abruptly, especially when it has been in a stationary position for a short while. The same game logic works for both physics engines, but we have only showcased the AI movement using PhysX as it has proven to be the best physics engine. 

<img width="885" height="544" alt="image" src="https://github.com/user-attachments/assets/41505750-74c8-4955-bc1d-84f8d90a5719" />

https://youtu.be/EPvRalLaDRc