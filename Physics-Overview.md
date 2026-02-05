**_Game Physics_** involves the introduction of the laws of [physics](https://en.wikipedia.org/wiki/Physics) into a [game](https://en.wikipedia.org/wiki/Simulation) engine for the purpose of making the game appear more realistic to the observer. Typically, game physics simulation is only a close approximation to actual physics and computation is performed using discrete values at optimal update rate for gameplay. As the processor speed is more important than the simulation accuracy, physics engines are designed to produce results in real-time at expenses of a real-world physics approximation. The simulation progresses at a timestep, that is the time interval between updates or delta time, which can be either fixed or variable. A variable timestep means that the game state is updated once per tick and the time interval is calculated from the previous update. A fixed timestep updates the game state a variable number of times per tick at the same time interval. The engine works with a variable delta time and physics simulation results may vary depending on the timestep rate, i.e. slow computers will experience undesired physics behavior. 
Game physics implement collision detection systems for determining the intersection of two or more objects, which in a discrete system are often solved using very simple rules. However, such system ignores what happens between the previous and current steps, as some collisions might not be detected. In this case we use an expensive technique that attempt to find when two bodies collide between simulation steps, that is a continuous collision detection system. In order to optimize the collision detection process, we generally split it in two phases: broad phase and narrow phase. The broad phase limits the number of pairs that need to be checked for collision by sorting the bounding volume of each body. Bounding volumes are simple geometrical approximation that encapsulates an object for fast intersection calculations. This may be a [bounding box](https://en.wikipedia.org/wiki/Bounding_box), sphere, or [convex hull](https://en.wikipedia.org/wiki/Convex_hull).  When the bounding volumes of two bodies overlaps, they are sent to the narrow phase to test their specific shapes, usually concave or convex, by a more precise and time-consuming algorithm. The convex meshes are used to improve the physics performance as they have properties that allow doing maths efficiently in physics system. The convex geometry must be completely closed and have no holes in it. 
During this phase, if any intersection is detected between collision meshes, the collision system calculates the time of impact (TOI), computes the contact points and reports the set of intersecting points (contact manifold) that will be used to solve the collisions.
Aside of reporting collision events, any collision system should be able to handle ghost triggers, support collision groups, and perform raycasting and shapecasting. In ray casting, it is traced an invisible line between two points in the game world, and the process will return collision information from objects that have been hit along the way. If we want more accurate collision information, we use shape casting which performs a more expensive calculations to check collision from a straight line using a geometrical shape. A ghost trigger is a volume with no collision response that any game can use to detect which dynamic objects entry and exit the area. A collision group allows to classify objects that can collide or not with each other’s. It also optimizes the simulation as we are grouping objects which can potentially collide against each other, and therefore reducing the geometry checking overhead.
Game physics use the Newtonian physics model to simulate the motion of physical objects within the environment. The foundation of dynamics is concerned with the study of [forces](https://en.wikipedia.org/wiki/Force_(physics)) and their effects on [motion](https://en.wikipedia.org/wiki/Motion_(physics)), that is, how the [forces](https://en.wikipedia.org/wiki/Force_(physics)) acting on the bodies affect the linear and rotational properties of the physical bodies in the simulation, and how it responds to collisions with other physical bodies. Any game physics engine use the dynamics of a rigid body system which is described by the laws of [kinematics](https://en.wikipedia.org/wiki/Kinematics), specifically the application of Newton's second law ([kinetics](https://en.wikipedia.org/wiki/Newton%27s_laws_of_motion)). The solution of these equations of motion provides a description of the position, the velocity and the acceleration of the individual components of the system and overall the system itself, as a function of time. The assumption that the bodies are rigid, which means that they do not deform under the action of applied forces, improves the simulation performance as it simplifies the analysis of the dynamics of solids.
Physical materials are used to define the response of a physical object when interacting dynamically with the world. After collision, the reaction depends on both properties; friction or resistance of the object that produce movement, and bounciness of the object. They are respectively known as restitution and friction coefficients which are usually expressed in a positive floating-point number. Restitution describes how bouncy is an object, static friction is used when an object is at rest on a surface, and dynamic friction is used when an object is in relative motion. The engine physics systems let us specify these coefficients on a material-by-material basis, which isn’t exactly the most accurate approach. The values can be found in the following file /Assets/Config/physics.xml:

```cpp
struct GraphNode
{
   unsigned short id;
   unsigned short actorid;
   unsigned short clusterid;

   float tolerance;
   Vec3Float position;
   std::vector<ArcNode> arcs;
   std::vector<ActorNode> actors;
   std::vector<ClusterNode> clusters;
   std::vector<VisibleNode> visibles;
```

The arc node has an id, a weight which is used to size the arc in terms of travelling time (in seconds), an arc type based on the game actions such as move, fall, jump, teleport or jumppad push, and a unique node to which is connected. As we mentioned, the transition has a discrete list of positions, weights and a list of nodes which represent the closest node to every position in the list and is used for checking visibility.

```cpp
struct ArcNode
{
   int id;
   unsigned short type;
   unsigned short nodeid;
   float weight;

   std::vector<float> weights;
   std::vector<unsigned short> nodes;
   std::vector<Vec3> positions;
```

Cluster and Actor pathing classes are another important precomputed data in which we have stored the paths to the accessible clusters and actors for all the nodes in the map. Cluster pathing has a type which can be either jumping or moving, a target node which belongs to the cluster destination and a transition node which is the next node to go. Actor pathing has the same data as cluster pathing but adds the targeted item id.

```cpp
struct GraphCluster
{
   unsigned short id;
   unsigned short node;

   std::vector<unsigned short> nodes;
   std::map<unsigned short, unsigned short> nodeActors;
   std::map<unsigned short, unsigned short> visibles;
```

The waypoint graph is created via physics simulation for a particular character shape. We have implemented the CreatePathingMap function in QuakeAIManager class which is a flooding algorithm for generating and connecting waypoints to every part of the virtual world based on the different actions that a character controller can do such as moving, jumping or falling. First, we need a set of starting points distributed along the map so that the algorithm can reach every accessible area of the map. This can be done in QuakeAIEditorView class by selecting the create map option which by default adds nodes for each item available in the map as well as the respawn spots. It also allows us to manually place nodes which are important for reaching key areas. After completing the initial setup, we can now proceed to start the physics simulation calling the SimulatePathing function in QuakeAIManager class. 

```cpp
//map generation via physics simulation
void QuakeAIManager::CreatePathingMap(ActorId playerId, 
const PathingNodeVec& pathingNodes, std::shared_ptr<PathingGraph>& graph)
{
   SimulatePathing(graph);

   //save checkpoint
   std::wstring levelPath = L"ai/quake/" + 
       ToWideString(Settings::Get()->Get("selected_world")) + L"/map.bin";
   GameLogic::Get()->GetAIManager()->SaveGraph(
       FileSystem::Get()->GetPath(ToString(levelPath.c_str())), graph);
```

We create the waypoint map according to the character controller physic system. At every simulation step. It simulates character actions such as move, jump or fall that can create new waypoints nodes in the open set for further analysis. As the name suggests, the open set are nodes on the ground added during the move simulation that will be processed later, and the closed set are used to keep track of the already processed nodes. 

```cpp
while (!mOpenSet.empty())
{
     // grab the candidate
     PathingNode* pNode = mOpenSet.front();
     SimulateMove(pNode, graph);

     // we have processed this node so remove it from the open set
     mClosedSet.push_back(pNode);
     mOpenSet.erase(mOpenSet.begin());
}
```

All the simulations are updated at 60 Hertz (0.0166 milliseconds) and performed exactly the same way as the character would do in-game. We have decomposed the simulations in different game actions:

• Movement simulation. From the open list we take a new node to process. We set up the physics world with the character controller placed at the node position and simulate the movement in all directions. 
If the physics system doesn’t detect that the character is on the ground, we simulate the character falling in the current direction until we touch the ground or the simulation time expires. If the character controller has landed on ground, we continue the movement simulation otherwise we skip it. Notice that we have a vector which stores all the positions during the simulation and only when player is on ground it takes the interpolation. That is because in QuakePhysic class, the character controller is uniformly updated in 4 steps (60 Hertz / 4) and that creates interpolated positions from which we will only take on ground positions for further processing.

```cpp
if (!isOnGround)
{
    isOnGround = true;
    transform = gamePhysics->GetTransform(mPlayerActor->GetId());
    movements.push_back({ transform, isOnGround });
}
else gamePhysics->GetInterpolations(mPlayerActor->GetId(), movements);
```

Once we have checked that the character is on ground and that we are not close to any other node, we keep the movement simulation for the current direction until the character stalls by presumably colliding against any obstacle or wall. We check this in the FindClosestMovement() function by comparing the current position with the other simulated positions, if any of them are close to the current position we assume that the character has stopped and the simulation at that direction ends, otherwise we keep the movement simulation with the new position and repeat the same steps.
When the simulation has ended, all the new positions on ground will be either created as a waypoint node or connected to the closest waypoint node. We set a minimum distance “GROUND_DISTANCE” for each simulated position from its closest node and only if is within range we might connect it to the closest node, otherwise we have a new potential waypoint node. We need to pass three more tests before a new waypoint node is created. The first test is to use the shapecasting function of the physics system to check there are no collisions with the shape of the character controller from a starting to an ending point. The second test is the cliff control which prevents any position on the surface getting too close to a cliff. We have empirically set a distance higher enough from the ground that could be considered a steep slope and not just a stair or an inclined surface. The third test is the penetration control which the physics engine performs in order to check that the character controller is not “slightly” penetrating any surface (i.e. a wall)

```cpp
std::optional<Vector3<float>> collision, collisionNormal;
ActorId actorId = gamePhysics->ConvexSweep(
	mPlayerActor->GetId(), start, end, collision, collisionNormal);
if (!collision.has_value() || actorId != INVALID_ACTOR_ID)
{
    if (!Cliff((*itMove).first.GetTranslation()) &&
	!CheckPenetration(mPlayerActor->GetId(), (*itMove).first.GetTranslation()))
    {
	PathingNode* pNewNode = new PathingNode(GetNewNodeID(),INVALID_ACTOR_ID, (*itMove).first.GetTranslation());
```

If it hasn’t found any collision, then we add a new pathing node to the graph, and it will add an arc of moving or falling type which connects the new created node with the starting node if its length is within a minimum and a maximum specified range. The arc will also include the interpolated transitions and weights.
In case that the new simulated position is within the established minimum distance range and very close to the node we want to connect with, then we only need to pass the shapecasting test in order to add an arc of moving or falling type which connects the current node with the closest node that we have found. Again, they must be within a specific range and the transition with their interpolations will be added as well.

During the movement simulation, the physics collisions are temporally activated in order to detect the items such as weapon, ammo, armor or health, and the triggers, such as teleporter or jumppad that the character controller can come across on the ground. It is implemented in the QuakeAIManager delegate function PhysicsTriggerEnterDelegate which stores a list of actors’ positions that will be processed right after the movement simulation. Basically, it searches for the closest node for each item or actor and if their bounding boxes are intersecting then we identify it as actor node. In addition, we have stored the trigger actors separately in order to handle them distinctively, as we will describe in the following sections.

• Jumppad simulation. A jumppad is a structural element that allows a character controller to reach higher parts of the level by being quickly launched upward. In the trigger actor node list, we take the trigger push actors and simulate them as jumps in direction to the jumppad targets.

```cpp
if (pItemActor->GetComponent<PushTrigger>(PushTrigger::Name).lock())
{
   std::shared_ptr<PushTrigger> pPushTrigger = 
pItemActor->GetComponent<PushTrigger>(PushTrigger::Name).lock();

   pClosestNode->RemoveArcs();
   triggerNodes[pClosestNode] = pItemActor->GetId();
   SimulateTriggerPush(pClosestNode, pPushTrigger->GetTarget(), graph);
}
```

Any jumppad push force is proportional to the distance between the ground node position and the target destination. We set up the physics system with the character controller placed on the ground node in direction to the target and then apply the jump force. The next step is to simulate the gravity force acting against the jump force as it would happen in the game. 

```cpp
gamePhysics->Fall(mPlayerActor->GetId(), fall);
gamePhysics->Move(mPlayerActor->GetId(), jump);
gamePhysics->Jump(mPlayerActor->GetId(), jump);
gamePhysics->OnUpdate(mSimulationStep);
```

Finally, if we land on a node that isn’t the jumppad actor, we add a new arc of pushing type indicating the goal node, the weight measured as time that it took to reach the goal, and the transitions.

```cpp
//we store the jump if we find a landing node
PathingNode* pEndNode = graph->FindClosestNode(transform.GetTranslation());
if (pNode != pEndNode)
{
   if (pEndNode != NULL && pNode->FindArc(pEndNode) == NULL)
   {
        if (pEndNode->GetActorId() == INVALID_ACTOR_ID || 
            pNode->GetActorId() != pEndNode->GetActorId())
        {
            PathingArc* pArc = new PathingArc(GetNewArcID(), AT_PUSH, pEndNode, totalTime);
```

• Teleporter simulation. A teleporter is a structural element that gets a character to certain spots in the map instantaneously. In the trigger actor node list, we take the trigger teleport actors and simulate them as spawning positions at the teleporter target.

```cpp
if (pItemActor->GetComponent<TeleporterTrigger>(TeleporterTrigger::Name).lock())
{
   std::shared_ptr<TeleporterTrigger> pTeleporterTrigger =
       pItemActor->GetComponent<TeleporterTrigger>(TeleporterTrigger::Name).lock();

   pClosestNode->RemoveArcs();
   triggerNodes[pClosestNode] = pItemActor->GetId();
   SimulateTriggerTeleport(pClosestNode, pTeleporterTrigger->GetTarget(), graph);
}
```

The simulation consists on placing the character at the target destination and if it hasn’t land on ground, we apply the gravity force until it lands on a ground node that isn’t the teleporter actor. In that case, we add a new arc of teleporting type indicating the goal node, the time it took to reach the goal and the transitions.

```cpp
PathingNode* pEndNode = graph->FindClosestNode(transform.GetTranslation());
if (pNode != pEndNode)
{
   if (pEndNode != NULL && pNode->FindArc(pEndNode) == NULL)
   {
	if (pEndNode->GetActorId() == INVALID_ACTOR_ID || 
            pNode->GetActorId() != pEndNode->GetActorId())
	{
              PathingArc* pArc = new PathingArc(GetNewArcID(), AT_TELEPORT, pEndNode, totalTime);
```

• Jump simulation. From the closed list we take all the processed nodes and consider only those which aren’t trigger actors. We set up the physics world with the character controller placed at the calculated node position and simulate the jumps in all directions. We apply the required push force to jump and simulate gravity force against the jump force. 

```cpp
gamePhysics->Fall(mPlayerActor->GetId(), fall);
gamePhysics->Move(mPlayerActor->GetId(), jump);
gamePhysics->Jump(mPlayerActor->GetId(), jump);
gamePhysics->OnUpdate(mSimulationStep);
```

We store the landing node and check that it isn’t the starting node. Next, we want to verify that the jump can be successfully reproduced by performing the same jump from the starting node in direction to the previously calculated landing node. If the new jump has reached or is close to the previous landing node then we create a new arc of jumping type, alongside with their transitions.

```cpp
//we store the jump if we find a landing node
if (Length(pEndNode->GetPosition() - transform.GetTranslation()) <= PATHING_DEFAULT_NODE_TOLERANCE)
{
   PathingArc* pNewArc = new PathingArc(GetNewArcID(), AT_JUMP, pEndNode, totalTime);
   pNode->AddArc(pNewArc);
```

• Fall simulation. From the closed list we take all the processed nodes and consider only those which aren’t trigger actors. We set up the physics world with the character controller placed at the calculated node position and move in all directions. 

```cpp
Normalize(direction);
gamePhysics->Move(mPlayerActor->GetId(), direction * mMoveSpeed);
gamePhysics->SetGravity(mPlayerActor->GetId(), mGravity);
gamePhysics->OnUpdate(mSimulationStep);
```

If the character is not touching ground right after we have moved it, then we are in a falling simulation. We only need to apply the gravity force while moving the character in the same direction.

```cpp
fall[AXIS_X] = direction[AXIS_X] * mFallSpeed[AXIS_X];
fall[AXIS_Z] = direction[AXIS_Z] * mFallSpeed[AXIS_Z];
fall[AXIS_Y] = -mFallSpeed[AXIS_Y];

gamePhysics->Fall(mPlayerActor->GetId(), fall);
gamePhysics->OnUpdate(mSimulationStep);
```

We store the falling ending node and check that it isn’t the starting node. Next, we want to verify that the fall can be successfully reproduced by performing the same falling simulation from the starting node in direction to the previously calculated falling ending node. If the new fall has reached or is close to the previous falling ending node then we create a new arc of falling type, alongside with their transitions.

```cpp
//we store the falling action if we find a landing node
if (Length(pEndNode->GetPosition() - transform.GetTranslation()) <= PATHING_DEFAULT_NODE_TOLERANCE)
{
   PathingArc* pNewArc = new PathingArc(GetNewArcID(), AT_FALL, pEndNode, totalTime);
   pNode->AddArc(pNewArc);
```

At this point we have completed the waypoint graph for pathfinding, but we still need to compute visibility data, create transitions and group nodes in clusters. 

```cpp
//map generation via physics simulation
void QuakeAIManager::CreatePathingMap(ActorId playerId, 
const PathingNodeVec& pathingNodes, std::shared_ptr<PathingGraph>& graph)
{
   // we obtain visibility information from pathing graph 
   SimulateVisibility(graph);
   // create transitions associated to closest node
   CreateTransitions(graph);
   // we group the graph nodes in clusters
   CreateClusters(graph, MAX_CLUSTERS);
	
   GameLogic::Get()->GetAIManager()->SaveGraph(
	FileSystem::Get()->GetPath(ToString(levelPath.c_str())), graph);
```

We simulate visibility by raycasting every node with others, and we only add nodes in the visible list if the raycast hasn’t detected any collision. Although it is desirable to apply multiple raycasting and know which parts are visible in the node, we have only applied a single raycast due to time/space limitations and also not overcomplicate it. As algorithm is very time-consuming, since it has to raycast each pair of nodes from the entire level, we cast multiple rays concurrently. 

```cpp
Concurrency::parallel_for_each(
   begin(graph->GetNodes()), end(graph->GetNodes()), [&](auto& node)
{
   PathingNode* visibleNode = node.second;
   Vector3<float> end = visibleNode->GetPosition() +
       (float)mPlayerActor->GetState().viewHeight * Vector3<float>::Unit(AXIS_Y);

   std::vector<ActorId> collisionActors;
   std::vector<Vector3<float>> collisions, collisionNormals;
   gamePhysics->CastRay(
        muzzle, end, collisionActors, collisions, collisionNormals);
```

Each arc in the graph has a list of transition positions that can’t be realistically processed for visibility since there are hundreds of millions of pair transition combinations. For this reason, the function CreateTransitions simplifies the transition visibility by associating every transition position with its nearest node. The drawback is that it doesn’t represent exactly the same position, especially if the transition is on air, which could cause inaccuracy when calculating players visibility. Further memory optimizations that we haven’t yet implemented could be representing the transition as simple equation instead of a list of 3D points.

Clustering is the last step in which the function CreateClusters run the K-Means algorithm with an estimated number of clusters distributed uniformly throughout the waypoint graph. Although it gives us robust results, the map editor tool should also allow us to manually change the cluster grouping so that the user can make adjustments for improving the decision-making exploration. For example, enclosed areas with structural elements are better represented using multiple clusters with fewer nodes, whereas open spaces would only require of few clusters including more nodes.

```cpp
   //Running K-Means Clustering
   unsigned int iters = 100;
   KMeans kmeans(totalClusters, iters);
   kmeans.Run(points);

   std::map<unsigned int, PathingNodeVec> clusterNodes;
   for (Point point : points)
   {
      PathingNode* pathNode = graph->FindNode(point.GetId());
      pathNode->SetCluster(point.GetCluster());

      clusterNodes[pathNode->GetCluster()].push_back(pathNode);
   }
```

After we have constructed the map with clusters, we need to assign to each cluster a representative node which usually is the center. However, for the decision-making is very important to explore nodes with greatest visibility to maximize the possibilities of action. Therefore, we have added the most visible node for each cluster along with the actors which are within the cluster.
Cluster precomputing consists on creating a cluster graph in which each pathing node finds the optimal way to reach each accessible cluster for any movement type, in our context for both running and jumping actions. We use the Dijkstra pathfinding function provided by the game engine which is the most expensive pathfinding algorithm but it always finds the most optimal path. We didn’t use the popular pathfinding algorithm A* (AStar), which is faster at finding the absolute cheapest path and uses a heuristic function to guarantee that A* finds the optimal solution. However, the A* algorithm wouldn’t find the optimal path in our game since the heuristic function is based on the distance to the goal pathing node and that is misguiding when there are teleporters on the map.
Aside from path clustering, each pathing node tries to find all the item actors, calculates the optimal path to reach each one of them for any movement type (running and jumping), and adds them in the pathing node as pathing actor. In summary, we have precomputed and saved paths to every cluster and actor from every node for jumping and moving actions by running in parallel the Dijkstra pathfinder.

```cpp
Concurrency::parallel_for_each(
   begin(graph->GetNodes()), end(graph->GetNodes()), [&](auto& node)
{
   PathingNode* pathNode = node.second;

   ClusterPlanMap clusterPlans;
   //add cluster transitions with jumps and moves
   graph->FindPathPlans(pathNode, searchClusters, clusterPlans);
```

**_Decision-making  phase_**. The sense-think-act cycle is separated distinctively in two main classes QuakeAIManager and QuakeAIView.

<ins>_Sensing_</ins>. The QuakeAIManager class is designed to control the AI logic of the game. In this class we define the agent’s beliefs and implement their self-awareness in the virtual world, what it perceives through the stimulus interpreter and what it guesses about the game state and other player intentions. This class manages such information in the PlayerView and PlayerGuessView structs.

```cpp
struct PlayerGuessView
{
   bool isUpdated;
   PlayerData data;
   PlayerData simulation;
   std::map<ActorId, float> items;
   std::map<ActorId, std::map<ActorId, float>> guessItems;
   std::map<ActorId, PlayerData> guessPlayers;
   std::map<ActorId, PlayerData> guessSimulations;
};

struct PlayerView
{
   bool isUpdated;
   PlayerData data;
   PlayerData simulation;
   std::map<ActorId, float> gameItems;
   std::map<ActorId, PlayerGuessView> guessViews;
};
```

We have developed a guessing system that manages information about the current players and what the players are guessing about the other players’ plans. Whether it is guessed or not, they inform about the players state, their current pathing plan, targets to attack, weapons to use and items to take. This information is updated in the OnUpdate method of the QuakeAIManager class, and it carries out the guessing process for every character by using perfect information about the game items state, as well as the decision-making output for predicting what the opponent is going to do. As we have discussed, it is not desirable to use perfect information, and it needs to be improved since we certainly have a fitting environment for doing research. For example, this problem could be tackled using probabilistic models to make predictions and AI expert systems that deal with uncertainty. 

The OnUpdate method updates the current plan and items state for each player in real-time, that is, we advance the pathing plan at the elapsed time of the game loop.

```cpp
PlayerView playerView; 
GetPlayerView(pPlayerActor->GetId(), playerView);
playerView.data.planWeight += deltaMs / 1000.f;

//update player items
UpdatePlayerItems(pPlayerActor->GetId(), playerView);
UpdatePlayerView(pPlayerActor->GetId(), playerView, playerView.data.planWeight);
```

Next, we update the guessing player from the current player view. For doing so, we always check if there is any update (or simulation) from the decision-making process which has the most up-to-date guessing data. Note that we also check if the current guessing path is empty in order to update the guessing data with the decision-making simulation. This is a simple mechanism to ensure that we have consistent updates for the players’ guessing and we are not changing to different guessing plans frequently. The current policy to update with the first plan is not optimal and we should implement a better prediction system for long-term guessing plans. This is important because the guessing data is how the player predicts the opponent’s intention and if it is not consistent then our player will behave without any clear plan. Afterward, we update what the guessing player is guessing about our character which is also provided by the decision-making process.

```cpp
PlayerGuessView& playerGuessView = playerView.guessViews[pOtherPlayerActor->GetId()];
bool isPlayerGuessUpdated = playerGuessView.isUpdated;
if (playerGuessView.isUpdated)
{
   playerGuessView.isUpdated = false;

   if (playerGuessView.data.plan.path.empty())
       playerGuessView.data = playerGuessView.simulation;

   if (playerGuessView.guessSimulations[pPlayerActor->GetId()].plan.id != -1)
       playerGuessView.guessPlayers[pPlayerActor->GetId()] = 
```

The update check items that both guessing players presumably have picked up. If any player finds out that any item which is supposed to be taken is still available, then immediately distrusts the guessing plan and reset it with perfect information about the other player’s state. Again, this is not desirable, and we need to work on a prediction plan. We perform a visibility test between players, if both can see each other, then we reset their guessing items, update their guessing plans with their current real state and run right away the awareness decision-making. In other case, we check for both guessing players whether the guessing items have been reset or if the player can see the other guessing player when it was not supposed to. If any of the checking is true, it means that their guessing plan must be distrusted and their guessing items as well as their guessing state shall be reset. In other cases, we continue with the same guessing plan, update the player guessing items with those items that we have taken so far and update the world item’s state in coherence with the player’s guessing items.

```cpp
PathingNode* playerNode = 
mPathingGraph->FindClosestNode(pPlayerTransformComponent->GetPosition());
if (playerNode)
{
   bool resetGuessItem = 
   CheckPlayerGuessItems(playerNode, playerGuessView, pPlayerActor->GetId());

   std::shared_ptr<TransformComponent> pOtherPlayerTransformComponent(
      pOtherPlayerActor->GetComponent<TransformComponent>(TransformComponent::Name).lock());
   if (pOtherPlayerTransformComponent)
   {
      PathingNode* otherPlayerNode = 
         mPathingGraph->FindClosestNode(pOtherPlayerTransformComponent->GetPosition());
      bool resetOtherGuessItem = CheckPlayerGuessItems(otherPlayerNode, playerGuessView);
```

QuakeLogic informs the QuakeAIManager about certain events such as player spawning, items taken, collisions with teleporters and jumppads. The SpawnActor method is called after a player respawns, it updates the world game items, reset the current players plans to the new position and the player guessed plans to any random position as it is unknown to other players. The other events are being handled by DetectActor method in QuakeAIManager class which will reset the player guessing plan in case that any noise is detected within a reasonably close radius, we assume that other players would notice it. In that case we reset their beliefs with perfect information about the other player current state.

```cpp
//update player guess
UpdatePlayerGuessState(deltaMs, playerGuessView);
UpdatePlayerGuessState(deltaMs, playerGuessView, pPlayerActor->GetId());

//update guess items
UpdatePlayerGuessItems(deltaMs, pPlayerActor->GetId(), playerGuessView);
UpdatePlayerGuessView(pPlayerActor->GetId(), playerGuessView, isPlayerGuessUpdated);
```

<ins>_Thinking_</ins>. The runtime decision-making is an asynchronous process which is being continuously executed for each player with the current state and beliefs.  There are four asynchronous processes implemented in QuakeAIManager and only two of them are being executed in parallel (one per NPC), that is, if both players are not seeing each other it will be executed both guessing processes, otherwise it will be executed the decision processes.

```cpp
Concurrency::create_task([&]
{
        //guessing decision making
	QuakeAIManager* aiManager = dynamic_cast<QuakeAIManager*>(mAIManager);
        aiManager->RunHumanGuessing();
});
Concurrency::create_task([&]
{
	//aware decision making
	QuakeAIManager* aiManager = dynamic_cast<QuakeAIManager*>(mAIManager);
	aiManager->RunHumanAwareDecision();
});
```

The guessing runtime process checks first if the players’ current position is close to what the players guessing is thinking about the players current position (either IsCloseHumanGuessing or IsCloseAIGuessing method). Currently we have only checked their position but we need to compare the other states so we can run either a single decision-making instance for both player and guessing player, or we run in two separated times the decision-making. One for the player guessing and the other for the current player. Also, it is worth noting that the separated decision-making takes longer time to be executed, that is why we prioritize to run single decision-making process.
We have already explained that our decision-making algorithm consists on simultaneous simulations between the players in which they try to apply their best policy for winning. The single decision-making processes operate the same way and are optimized to be able to run about 3 or 4 times per second. We manage to do it by reducing the surrounding cluster exploration, available items exploration and parallelizing the simulations as they can run independently. We can describe this process in the following steps:

• Initialization. We get the evaluated player status (health, armor, weapon and ammo), and the player plan (pathing nodes, weapon target and selected weapon). On the other hand, we also have the other player guessing status and plan, as well as excluding items that presumably have taken. As average, this algorithm takes 0.3 seconds to be successfully executed, and that is the time we initially need to advance from the current player’s plan. This is important because the decision-making will give us an accurate result taking into account the first 0.3 seconds of actions from the player.

```cpp
//we need to advance the players path plan total time exactly what it takes 
//the decision making algorithm to be executed (in sec)
PlayerView playerSimulation = playerView;
playerSimulation.data.planWeight = 0.3f;
playerSimulation.data.planWeight += playerPathWeightOffset;
playerSimulation.data.plan.weight = playerPathWeightOffset;
UpdatePlayerState(playerSimulation);

//we need to advance the opponents path plan total time only to the 
//otherplayer's arc target position
PlayerGuessView aiGuessSimulation = aiGuessView;
aiGuessSimulation.data.planWeight = 0.f;
aiGuessSimulation.data.planWeight += aiGuessPathWeightOffset;
aiGuessSimulation.data.plan.weight = aiGuessPathWeightOffset;
UpdatePlayerGuessState(aiGuessSimulation);
```

We also need to pass to the decision-making algorithm the state of the items which the player is guessing from the virtual world. As mentioned before, we take perfect information to make things easier but also it needs to be updated with the players’ beliefs about what might have been already taken. 

```cpp
// update the guess items from the world
// for the time being is perfect information to make things easier
std::map<ActorId, float> gameItems = playerView.gameItems;

// update the items which are guessed to be taken
for (auto const& aiGuessItem : aiGuessView.items)
   if (gameItems.at(aiGuessItem.first) == 0.f)
gameItems[aiGuessItem.first] = aiGuessItem.second;

gameDecision.evaluation.playerGuessItems = gameItems;
gameDecision.evaluation.playerDecisionItems = gameItems;
```

• Evaluation. The most challenging part of the decision-making is how to optimally explore all the players’ actions within a limited time space (around 0.3 seconds).  If we were to brute-force all the possibilities, it would give us many combinations which are unmanageable for the runtime algorithm. That is why we have implemented a set of functions which build paths to surrounding clusters and item actors.

```cpp
void BuildPlayerPath(const AIAnalysis::PlayerSimulation& playerSimulation…);
void BuildExpandedPath(std::shared_ptr<PathingGraph>& graph…);
void BuildExpandedActorPath(std::shared_ptr<PathingGraph>& graph…);
bool BuildPath(std::shared_ptr<PathingGraph>& graph, 
PathingNode* clusterNodeStart, PathingNode* otherClusterNodeStart…);
bool BuildLongPath(std::shared_ptr<PathingGraph>& graph…);
bool BuildLongestPath(std::shared_ptr<PathingGraph>& graph…);
```

The BuildPath function takes the closest clusters, most of them reachable by running and some of them by jumping from each player, and determine using parallel loops the area of visibility, that is which nodes are visible from each player’s area. The decision-making does explore clusters which are visible from each player’s evaluation area and that is around one hundred nodes closer to the player or further away if there aren’t any visible nodes at close range. This is a key part for effective evaluation since we are only exploring visible nodes from each player’s zone that could also be further expanded. Take a look how the pathing cluster code is created:

```cpp
 unsigned long long pathingClusterCode = 
(unsigned long long)pathingCluster->GetType() << 60 | 
(unsigned long long)clusterNodeStart->GetId() << 46 |
(unsigned long long)pathingClusterNodeEnd->GetId() << 32 | 
(unsigned long long)pathingCluster->GetType() << 28 |
(unsigned long long)pathingClusterNodeEnd->GetId() << 14 | 
(unsigned long long)pathingClusterNodeEnd->GetId();
```

It has two parts, the starting pathing cluster and the ending pathing cluster, in this case it ends in the same node from the starting pathing cluster. But as we can see in the function BuildExpandedPath, it is also possible to expand to a different ending pathing cluster.

```cpp
BuildExpandedPath(graph, maxPathingClusters, otherClusterNodeStart,
otherClusterPaths, otherClosestClusterPaths, otherClusterPathings, 
otherClusterNodePathPlans);

BuildExpandedPath(graph, maxPathingClusters, otherClusterNodeStart,
otherClusterPaths, otherClosestClusterPaths, otherClusterPathings, 
otherClusterNodePathPlans);
```

The idea of expanding to a second pathing cluster is that we take a set of surrounding nodes from the ending node so we can have more pathing combinations for evaluation and not just single linear paths from one point to another. As always, we must limit the number of candidates due to runtime constraints.
If we have built any path, then we can proceed with actors’ evaluation which is done by the BuildActorPath function for each player’s action type, jumping and running. One of the critical challenges that we have faced is how to effectively collect the items around the player in any given trajectory that is from the player starting node to the actor cluster destination. This indicates that there is a need to have a function which searches items in a limited time frame aligned with the actor cluster goal. As we can see, we don’t need to brute force all items’ combinations and most of them can be pruned since we only need to take into consideration the items which are relatively close to the actor cluster target. Depending on the importance of the item we calculate the time frame using the following code (in this case weight refers to the extra time that a specific item can add to reach an actor cluster target).

```cpp
std::vector<ActorId> searchActors;
game->GetAmmoActors(searchActors);
game->GetWeaponActors(searchActors);
game->GetHealthActors(searchActors);
game->GetArmorActors(searchActors);

std::map<ActorId, float> searchItems;
for (ActorId actor : searchActors)
   searchItems[actor] = 0.f;
CalculateWeightItems(playerDataIn, searchItems);
```

FindPathPlans uses the AIFinder class in which we have implemented AStar pathfinder only for actor nodes. This algorithm explores all the pathing actors and combines pathing trajectories which are within the weight (or time frame) indicated for the item actor which is being evaluated. The cost will be calculated from all the actors’ trajectories with the new actor, then we check whether the trajectory of this new actor along with the item weight is lower to add this new pathing actor trajectory in the open set for further evaluation.

```cpp
class AIFinder;

AIPlanNode* pPlanToCompare = mNodes[pActorToEvaluate->GetActor()].front();
float costForActorPlan = pPlanToCompare->GetWeight() + 
   searchItems.at(pActorToEvaluate->GetActor());

// figure out the cost for this route through the node
float costForThisPlan = planNode->GetWeight() +
   planNode->CalculatePathCost(planNode->GetPathingActor()->GetTarget(), pActorToEvaluate);
if (costForThisPlan > costForActorPlan)
   continue;

AddToOpenSet(planNode->GetPathingActor()->GetTarget(), pActorToEvaluate, planNode);
```

Once we have gathered all the possible actor path plans, we need to limit the number of plans which will be selected for simulations. Each selected player’s clusters for evaluation can have only one actor path and we will make sure that it contains actors that the player can take and that it has the best heuristic for that cluster. In case that the actor path is not among the evaluated clusters we add it, once we have validated the items worth, as a new actor and cluster pathing. It is worth noting that we have also added the cluster path offset in the calculation since the evaluation of the actor path starts with the node right after the offset. Also, the evaluation of each actor’s path is performed in parallel.

```cpp
std::map<PathingActorVec, float> actorsPathPlans;
FindPathPlans(clusterNodeStart, searchItems, actorsPathPlans, actionType);

Concurrency::parallel_for_each(
begin(actorPaths), end(actorPaths), [&](auto const& actorPath)
{
   std::map<ActorId, float> actors;
   PathingArcVec actorPathPlan = clusterPathStart;
   float actorPathWeight = clusterPathWeight - clusterPathOffset;
```

If we have successfully created any actor path plan, we will proceed to expand the closest actor path to the player position using the function BuildExpandedActorPath. It is very important to have expanded pathing clusters around close items, especially if they are important as it will have a big impact on performance.
In case that the BuildPath hasn’t found any path worth evaluating then we try it with the BuildLongPath function which as its name suggests it will build longer paths starting from clusters close to the first BuildPath range that will reduce the number of candidates which has been inspected previously. It does the same operation as BuildPath so I won’t describe it again. Finally, if the BuildLongPath doesn’t find any visible cluster then we call a third function BuildLongestPath which will directly add longests clusters for evaluation without checking visibility. From this point, we will call BuildActorPath for jumping and running actions, but we won’t expand them. As we have done in BuildActorPath, the plan offsets need to be added to each cluster path plan as well.

```cpp
// adding pathing offset to clusters path
if (playerPathPlanOffset.size())
   for (auto& clusterNodePathPlan : clusterNodePathPlans)
      for (auto it = playerPathPlanOffset.rbegin(); it != playerPathPlanOffset.rend(); it++)	
          clusterNodePathPlan.second.insert(clusterNodePathPlan.second.begin(), *it);
```

• Simulation. Up until this point, we have processed all the clusters of interest for each player, and we are ready to run the simulation. It consists on parallel execution for each player’s cluster pathing (it could also be actor pathing) with simultaneous actions in which one player traverse in discrete steps alternating with the other player’s discrete steps. There is an initial offset which each player needs to advance to correctly initialize the players position in the Simulation function. The offset is advanced (or removed) from actor pathing plan so we calculate which items can be taken along the way for each player and if there is a conflict in any item, it will be taken for the first one to get there. After it we can update the player’s inventory in PickupItems function. 

```cpp
std::map<ActorId, float> pathActors;
std::map<ActorId, float>::const_iterator itActor;
for (itActor = playerActors.begin(); itActor != playerActors.end(); itActor++)
{
   if (CanItemBeGrabbed((*itActor).first, (*itActor).second, playerData, gameItems))
   {
       if (otherPlayerActors.find((*itActor).first) != otherPlayerActors.end())
       {
           if (!CanItemBeGrabbed((*itActor).first, (*itActor).second,   otherPlayerData, gameItems) || 
               otherPlayerActors.at((*itActor).first) >= (*itActor).second)
          {
               pathActors[(*itActor).first] = (*itActor).second;
          }
       }
       else pathActors[(*itActor).first] = (*itActor).second;
    }
}
playerData.plan.ResetPathPlan(playerPathPlan);
PickupItems(playerData, pathActors, gameItems);
```

Visibility is an important factor for the decision-making to choose the right weapon depending on players distance and ammo availability. We must determine which one has the longest path and then splits each player’s visibility data in fixed weight step (in seconds) until it reaches the longest path weight. Notice that during the simulation, the visibility distance between both players may vary and that is why we need to calculate the visibility distance as average in multiple steps.
CalculateVisibility function will take the longest path plan as the main path for simultaneous move. Likewise, this function will advance the offset for each player and will move alternatively each player’s transition positions at every weight step. If the current evaluated player is on ground, then we update the visibility distance, height and time. Otherwise, we are not interested because it is not allowed shooting while being in air. There is also a time limit in which if we surpass 3 seconds then we stop calculating visibility as any time further is likely to be an unrealistic simulation. Finally, we also need to consider the case in which we have reached the final nodes for each player which are visible to each other, but the visibility time is too short. For that, we have added minimum visibility time (or weight).

```cpp
if (transitionNodes[index]->IsVisibleNode(otherTransitionNodes[otherIndex]))
{
   //lets check that we are in the visibile time frame
   if (visibilityIt != playerVisibility.end() && visibilityIt->first >= playerVisibleTime)
   {
       visibilityIt->second.moveDistance += 
          Length(otherTransitionPositions[otherIndex] - transitionPositions[index]) * currentWeight;
       visibilityIt->second.moveHeight += 
          (transitionPositions[index][AXIS_Y] - otherTransitionPositions[otherIndex][AXIS_Y]) * currentWeight;
       visibilityIt->second.moveTime += currentWeight;
   }
}
```

Next, we use visibility information to calculate the inflicted damage from both players with their available weapons in the CalculateDamage function. We make sure that the weapon is either available or already taken by the player, then we advance the weight (or time) until the moment it can be used, for example, if the player is switching the weapon it takes 0.5 secs. As we know, every weapon has their own specifications that is, the gauntlet and the lightning gun has a limited attack range, the machine gun and the shotgun has some deviation degrees which makes the bullets or pellets spread, and projectile weapons such as rocket launcher, grenade launcher and plasma gun are more effective to specific range distances, particularly the rocket launcher is better used in high grounds. With all this data, we can now calculate the total shot count for each average distance and therefore how much damage it causes.

```cpp
case WP_LIGHTNING:

// lets assign a firing threshold
if (visible.second.moveTime > 0.1f)
{
   if (visible.second.moveDistance <= 800)
   {
        shotCount = (int)ceil(visible.second.moveTime / fireTime);
	shotCount = shotCount > ammo ? ammo : shotCount;
	ammo -= shotCount;
	playerData.damage[weapon - 1] += damage * shotCount;
   }
}
```

Though we have already updated the player’s inventory in the PickupItems function, we still need to calculate the value of all the picked-up items. For each item that we have taken, we calculate a heuristic based on the travelled distance to get the item (the shortest the better), the quality of the item, the amount gained, and how important it is based on the player status.
Finally, we can calculate the heuristic which represents the real simulation value for both players. The CalculateHeuristic function is calculated based on three main pieces of information that we have obtained so far. The value of the items that the players have picked up during the simulation; The damage that the players have inflicted on each other using their best weapon; The health/armor and weapon status from both players to determine each player’s will of combat. We sum up all these values for a player and do the same for the other player, and if we subtract them, then we obtain the final heuristic.
Once we have returned from the Simulation function, we need to store the heuristic and the selected weapon for the decision-making process. Also note that there are multiple sections instead of only one in which the same Simulation is carried out. That is because besides the evaluated clusters from each player we also need to add each current player’s paths that we do store using the code ULLONG_MAX.

```cpp
if (otherPlayerDataIn.valid)
{
   PlayerData player(playerDataIn);
   PlayerData otherPlayer(otherPlayerDataIn);
   Simulation(evaluation, gameItems, player, playerPathPlan, playerPathOffset, 
	otherPlayer, otherPlayerPathPlan, otherPlayerPathOffset);
   playerSimulations[ULLONG_MAX] = player.heuristic;
   playerWeaponSimulations[ULLONG_MAX] = 
       (unsigned short)player.weapon << 8 | (unsigned short)otherPlayer.weapon;
```

In the QuakeAIManager class definition we can find 8 simulations functions separated in two groups, one for analysis purposes that we use in QuakeAIAnalyzer which is much slower, and the other is optimized for runtime simulations. Both groups execute the same logic, but the difference is that for analysis we use a lot of dynamic memory to display useful information. 

```cpp
// Analysis simulation
bool SimulatePlayerGuessingDecision(…);
bool SimulatePlayerGuessings(…);
bool SimulatePlayerGuessing(…);
bool SimulatePlayerDecision(…);

// Runtime simulation
bool SimulatePlayerGuessingDecision(…);
bool SimulatePlayerGuessings(…);
bool SimulatePlayerGuessing(…);
bool SimulatePlayerDecision(…);
```

• Decision. As we have discussed, the implementation consists on executing conservative minimax decision-making when the player’s health/armor condition is critical or weapon disadvantage and needs to play safe, and average decision-making for trying to engage in reasonable combats. This is done for the player that we are evaluating for making a decision, for the other player we simply run the average algorithm.
The minimax algorithm in which the player explores for every action what is the worst possible action from the opponent player and based on it decides what is the best action for the player to take. There is only one depth level for deciding what is the best action among them because of the runtime limitations.
When it comes down to average decision-making, we can think of this as a 2D matrix with row-column representing each players action and each cell contains the heuristic simulation. At the end of the row or column (depending on the player we are evaluating) we calculate the average, compare with the other averages and take the best of them. Since it is possible that there can be multiple actions which ends in the same cluster, we have implemented an optimization which runs the conservative minimax decision-making to guarantee that we are taking the best decision out of them.

```cpp
void PerformDecisionMaking(…);
void PerformGuessingMaking(…);
```

Now, all it remains is to run one last time the simulation of the best outcome, advance the plan the total time that the process took to be executed for both players, and update the PlayerView and the PlayerGuessView with both players simulations outcome. The PlayerView is a class which communicates the decision-making results to the acting agent by sending an updated plan which needs to be in sync with the current agents plan. That is why we advance the path plan the weight (time) of decision-making process execution.

<ins>_Acting_</ins>. The QuakeAIView exposes the decision-making intelligence through the agent’s actions. The OnUpdate method dictates how the agent carries out the different actions, such as running, falling, jumping, changing weapon and shooting. As we have mentioned, it works with the PlayerView class to communicate both sides, the decision-making and the agent. It updates the current players’ state and that includes inventory, weapon, health/armor status and pathing plan.

```cpp
std::shared_ptr<PlayerActor> pPlayerActor(
   std::dynamic_pointer_cast<PlayerActor>(GameLogic::Get()->GetActor(mPlayerId).lock()));
if (!pPlayerActor) 
   return;

QuakeAIManager* aiManager = dynamic_cast<QuakeAIManager*>(GameLogic::Get()->GetAIManager());
if (pPlayerActor->GetState().moveType != PM_DEAD)
{
    mCurrentPlayerData.Update(pPlayerActor);
```

The action plan gets updated every update step only if the player is on ground or in the air. It may happen that the player has moved through a teleport or being pushed by the jumpad in which case we need to advance the action plan to the targeted node. The other cases will check through the PlayerView if there is any decision-making update and if the current action plan can be updated with the new decision. The CanUpdateActionPlan function makes sure the new plan id is not the same as the current one, and that there is no valuable item very close to the player in the current plan which the new plan ignores. Before the current plan gets updated to the new one, we check that it connects with a nearby node from the current plan. If it doesn’t connect, then we do the other way around and check if the current player action node connects with a nearby node from the decision-making plan. There is a last attempt to force the connection if both checks have failed, and that is executing the path finder for a close area (it must be executed with real time constraint). If it is possible to update the action plan, then we call UpdatePlayerItems function for updating players’ item plan and UpdatePlayerWeapon function for selecting the right weapon in the current context. 

```cpp
PlayerView playerView;
aiManager->GetPlayerView(mPlayerId, playerView);
if (playerView.isUpdated)
{
   if (CanUpdateActionPlan(playerView.simulation))
   {
	…

        UpdatePlayerItems(playerView.simulation);
        UpdatePlayerWeapon(playerView);

        return updatedActionPlan;
```

Regardless of the outcome, we will advance the player’s pathing plan (either the new one or the current one). We make a distinction between jumping (including trigger push and teleport) and running. Both calculates the direction in the same way as a straight line from current node to target, since that is how we have done the pathing simulation. The differences are that while the player is running, we must check if the player is stuck, in which case we will invalidate the current plan. On the other hand, for jumping we make sure that this is being executed only one time. 

```cpp
if (mCurrentPlanArc)
   direction = mCurrentPlanArc->GetNode()->GetPosition() - currentPosition;
else
   direction = mCurrentPlayerData.plan.node->GetPosition() - currentPosition;	

Normalize(direction);
mYaw = atan2(direction[1], direction[0]) * (float)GE_C_RAD_TO_DEG;
```

The Yaw variable stores the result of the direction calculation and notice that there is another YawSmooth variable which will create a smoother camera transition between the current players direction and the new calculated one. When we reach the target node, we either need to change direction to the next node or if we are in the end, then we stop moving. As we know from the AI Map editor, nodes are very tightly connected, and it must be very precise when landing on the destination node. It must be very close to the destination point, following exactly the same trajectory as in the simulation and no unexpected behavior can happen, such as falling or getting stuck in a wall. As you recall, we have split the physics character update in four interpolated transformations per game step and that gives us the necessary precision for proper character movement. Otherwise, if we only apply a unique update the character will miss the landing destination point. The character controller is updated in the updateState function from the QuakePhysic class:

```cpp
///BulletCharacterController
void BulletCharacterController::updateAction(btCollisionWorld* collisionWorld, btScalar deltaTime)
{
	preStep(collisionWorld);
	playerStep(collisionWorld, deltaTime / 4.f);
	updateState();

	…

void BulletCharacterController::updateState()
{
   …
   Vector3<float> currentPosition = transform.GetTranslation();
   if (!aiView->UpdateActionPlan(currentPosition, 0.5f))
   {
       if (updatedActionPlan)
	   aiManager->UpdatePlayerView(mPlayerId, aiView->GetActionPlayer(), false);

	return;
   }
    …
```

The UpdateActionPlan function contains the logic which decides when to advance in the plan path. If the destination node contains any actor, then we need to make sure that we always reach that actor by checking the scalar product from the path plan nodes direction vector with the current player direction vector. In case that it doesn’t contain any actor we also check that the current distance to the destination node is below a threshold. Notice that this last check could miss any actor item and that is why we didn’t apply it for the first case.

```cpp
Vector3<float> fromNode = mCurrentPlanArc->GetNode()->GetPosition() - mCurrentPlayerData.plan.node->GetPosition();
Vector3<float> toNode = mCurrentPlanArc->GetNode()->GetPosition() - currentPosition;
if (mCurrentPlanArc->GetNode()->GetActorId() != INVALID_ACTOR_ID)
{
   if (Dot(fromNode, toNode) < 0)
   {
        updatedActionPlan = true;
   }
}
else if (Length(toNode) <= nodeMargin || Dot(fromNode, toNode) < 0)
{
   updatedActionPlan = true;
}
```

At this point, we need to update the velocity vector which represents player direction and speed, and the fall vector which represents gravity direction and force. For that purpose, we have defined the speed parameters for each action; jumping (normal or through triggers); falling and running. The player can only be in one of these three action states, and they are updated visually and physically by triggering its corresponding event.
The way that physics of the character works is not always reflected with the character visualization because of the physics limitations that we only apply the yaw rotation, even though visually it is also updated the pitch rotation. The TransformComponent of the PlayerActor class is used for rotation synchronization between the physical and visual character. PhysicComponent of the PlayerActor class is used for movement synchronization between the physical and visual character. Both synchronizations are updated in the SyncActorDelegate function of the Scene class, but it will only be applied once it has triggered their events, for rotation, jumping, falling or running. Finally, we only need to update the PlayerActor and the AI PlayerView with the new state.

```cpp
QuakeAIManager* aiManager =
   dynamic_cast<QuakeAIManager*>(GameLogic::Get()->GetAIManager());
if (aiManager)
{
   if (updatedActionPlan)
       aiManager->UpdatePlayerView(mPlayerId, mCurrentPlayerData, false);
   else
       aiManager->UpdatePlayerView(mPlayerId, mCurrentPlayerData);
}

mRespawnTimeMs = 0;
EventManager::Get()->TriggerEvent(
   std::make_shared<EventDataRotateActor>(mPlayerId, mYawSmooth, mPitch));

pPlayerActor->UpdateTimers(deltaMs);
pPlayerActor->UpdateWeapon(deltaMs);
pPlayerActor->UpdateMovement(velocity, fall);
```

The last action we need to update is firing the weapon which only happens if the player is on ground, it isn’t switching to a different weapon and it has a valid target to shoot. For weapons which have a low cooldown we do a simple raycast testing from the players’ position to the opponent’s position and if it hits then we will update the TransformComponent with the new rotation and change the player’s action to ACTION_ATTACK, so the players UpdateWeapon function can trigger the firing event. For weapons which have a longer cooldown, we do an additional test with the rocket bounding box shape, the convex sweep will make sure that there is nothing in the calculated trajectory that can collide against the projectile. The projectile is a hidden actor that sets its location and rotation vector relative to the pivoting eye and its constantly being updated so that the convex sweep function of the physics system can apply the correct shape transformation. It is also used for visualization debugging purposes.
