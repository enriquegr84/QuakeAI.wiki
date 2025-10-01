The development of the new approach has been separated into different classes. The QuakeAIManager class implements the main AI logic interface, defines the models, implements functions for loading and saving AI files, carries out physics simulations of the virtual world, updates the agent’s beliefs, and executes the decision-making processes. The QuakeAIEditorView class is the main AI editor interface for showing, editing and removing AI data of the virtual world. The QuakeAIAnalyzerView class is designed to facilitate debugging and visualization of the decision-making process, as well as the reproduction of matches which are recorded in serialized files. The QuakeAIView class implements the agent’s actions such as move, fall, jump, change weapon and shoot which are dictated by the decision-making process. They are in constant communication for updating the players’ status with the decision-making output. We will explain the implementation details in the following development phases:

**_Modelling phase_**. In the QuakeAIManager class are defined the data structures and algorithms necessary to represent a discrete approximation of the environment. Since the format in which we store the model data takes up a lot of memory space, we serialize the information using the Cereal header-only library which reversibly turns the data into compact binary encodings. The QuakeAIManager interface provides methods for saving, loading AI data of the virtual world and for processing it through physics simulation. The virtual environment is designed as a graph which contains nodes for pathing and visibility. Each node has an id, a position, possible item id, it belongs to a unique cluster, contains arcs and all the visible nodes of the map. The node is connected to other nodes through arcs that have extensions determined through the physics simulation and it is represented as a discrete list of positions called transition. The nodes are created very tightly on the ground for a better and accurate map representation which couldn’t be done with rigid and uniform arcs that can only connect nearby nodes. 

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
	PathingNode* pNewNode = new PathingNode(
	GetNewNodeID(),INVALID_ACTOR_ID, (*itMove).first.GetTranslation());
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