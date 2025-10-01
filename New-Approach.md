We have developed a Quake3 Arena mod as case scenario for implementing the proposed approach. The shooter consists on a weapon-based match between two players in a game arena. These games are known for being fast-paced combats in a closed map which contains multiple items strategically distributed in the map for assistance. This is a great scenario for AI research that we have restricted (for simplicity) to the use of important items such as health, armor, weapon and ammunition, and players can only do basic actions such as run, jump, pickup items, select a weapon, and shoot. Also, the player speed always remains constant (there is no acceleration), there is no fall damage and players can’t shoot while being in the air. For improving the game balance, it has been decided that whenever a player does score (frag) or commit suicide, both players will respawn with the initial stats, but the current map state remains unchanged. Another issue of high importance is that the game is not suitable for human playability due to limitations with the physics engine, and it is only used for showcasing AI matches.

<img width="886" height="539" alt="image" src="https://github.com/user-attachments/assets/e431455b-5ffd-4c2d-bcbc-29908a1efee3" />

The AI development can be separated in three main phases; The modeling phase in which it is implemented data structures and algorithms necessary to represent a discrete approximation of the virtual world. The decision-making phase in which it is implemented a time-limited decision-making algorithm that finds the most optimal heuristic in asynchronous threads for AI agents. During this phase, it is also defined the agent inner beliefs about the world state, and it is implemented the agent basic behavior to carry out the decision-making orders. In the challenging phase it is proposed a post-game processing algorithm that analyzes and evaluates the decision process of the human player. Unlike the decision-making algorithm, it has less time constraints since it can be processed after the game has ended.

* _**Modelling phase**_. There are two types of information that any shooter game requires, that is, path finding and visibility. Traditionally, games have used a waypoint system for pathfinding which requires manually connecting nodes for a particular player shape. Nowadays, modern games apply navigation meshes which simplifies the system by manually connecting convex meshes that players of any shape can traverse. In our case, we are interested in creating all the possible moves including run, fall, jump, teleport and jumppad push, that an agent can make to traverse any area. Due to the limited space of action that any designer can manually create, it is clear to us that automatic construction will bring more actions to explore and consequentially, it will improve the agent competitiveness. For this reason, we have decided to create a waypoint graph via physics simulation for a particular character shape. Every simulation step, it will be created or connected waypoint nodes based on the different actions that a character can do such as moving, jumping or falling. 
We have built an AI Editor tool which is designed to assist us with generating the map through simulation. The editor is very limited and do very basic operations such as creating nodes by moving and placing an AI agent to any spot. These are limitations that we have with the game engine and for the future it will be very important to build better editor tools. 
Initially it will allocate nodes for every item in the map as well as respawn points, as we can appreciate in the video below, but also it will allow us to create our own nodes, especially for areas which can be difficult to reach or do have conflictive geometry for the simulation. As an example, in the following picture we have created nodes that are slightly off from the edge from both sides and that was necessary so the physics simulation could connect the nodes through jumping. 
<img width="886" height="547" alt="image" src="https://github.com/user-attachments/assets/bd33beec-1f70-488e-b7fe-d6ff6534b979" />

https://youtu.be/9Q3pRobNtNs

Once we have created all the necessary nodes, we can start the physics simulation for full map processing with all the added nodes plus new ones that will be created during the simulation. Overall, the process took around 5-6 hours to be completed with a last generation computer specs. The AI Editor tool also allows partial map processing in which we can add new nodes to the map that will be only processed against the clusters that we have manually selected. Of course, this takes significantly less time than full map processing.

<img width="886" height="546" alt="image" src="https://github.com/user-attachments/assets/d11377dc-8f02-42c6-aeab-23070095807e" />

https://youtu.be/H4-BnndN7lE

After the full map processing has been completed, we can visualize the connectivity between nodes, as well as node information in the side menu panel such as node, id, cluster, position, their arcs information in the section below; arc id, connected node and arc weight (represented in time). The arcs transition is another important information for the decision making, and as you can see in the picture below, it is visualized using small boxes. The decision-making simulates the transitions for each character and check their visibility. It isn’t computationally feasible to check every transition position visibility because there are millions of transition combinations between player’s path. Instead, we had to do an approximation and associate each transition position to its nearest node, then the visibility will be determined by checking their associated close nodes. On the other hand, the distance between them can be calculated with the transition position.

<img width="886" height="506" alt="image" src="https://github.com/user-attachments/assets/e268c970-140a-4733-bbda-bec9e40fef00" />

https://youtu.be/glUShuK48vM

We can see that the falling and jumping arcs are the longest, and also that the weight information provides precise measure of each arc type; falling arc type (10); jumping arc type (14); moving arc type (0).  Notice that the moving arcs are restricted to a close-range weight and that is because we want the decision-making process to constantly update decisions that can change the course of action. Therefore, we need to be able to react as soon as we have reached the arc target node, meaning that the closer the nodes are, the faster we will start the new decision plan path. 
Another issue that we have detected is when there is a small gap on the ground that the algorithm wouldn’t detect it as a cliff (see picture below), then it can be possible that the physics simulation decides to join any nodes in that area. That is a problem as it can get the AI agent to be stuck, and we can only solve it by removing manually these conflicting arcs. The AI Editor tool let us remove nodes, arcs, and arcs of the same type (i.e. jumping arcs) and do a quick save (in few seconds) to keep the changes without doing a full AI saving which will take about 4-5 minutes.
We have also experienced that the stairs are not reliable places for jumping as the physics system might not be able to jump while the character is running on sloppy surfaces. Therefore, it was then decided to remove all jumping arcs on stairs (remove arc of the same type, RemoveType). This needs to be improved because it only removes node per node and ideally, we should be able to select clusters or group of nodes and remove the same type of arcs instantly. 

<img width="886" height="547" alt="image" src="https://github.com/user-attachments/assets/35b1cdaa-6cce-42a7-9aeb-5e8b0f524cdf" />

Since the simulation algorithm can generate so many nodes and connections that couldn’t possibly be explored by a runtime decision-making algorithm, we need to group the graph nodes in clusters.
Clustering is an unsupervised learning technique of finding unknown groups of data points in a way that data within a group is similar to each other but dissimilar to data from other groups. Specifically, we will apply the K-Means clustering which is a vector quantization method that follows a cluster partitioning approach based on the minimum Euclidean distance between data points and the cluster centroid. Although it is the most popular clustering algorithm as it offers a good balance between simplicity and effectiveness, distributing uniformly the graph node in clusters is not the best approximation for analyzing any map. The decision-making algorithm needs to explore efficiently the graph map and that can only happen if we can create the right amount of the clusters based on the different action possibilities. One crucial aspect in this clustering process is finding the appropriate representative node for each cluster which we have chosen to be the one with better visibility for exploring key game actions. In case that we don’t want to be seen, we will rely in neighbor clusters to make that happen, that is why a balanced and well distributed clustering is necessary. In the next picture, we have highlighted the representative nodes of each cluster, notice those which are close to the edges for better visibility.

<img width="886" height="543" alt="image" src="https://github.com/user-attachments/assets/ba73dccd-d70f-43db-bcc7-2b9b0e7aadfb" />

We have stated the importance of precomputed pathfinding data, which is carried out in the clustering process, so that decision-making system can focus exclusively on exploring the player actions per cluster. In the same way that the waypoint graph is generated with the available moves of a player shape, we generate the clustering graph for the running and jumping actions. For each node within the waypoint graph, it is calculated the path transitions to every cluster, as well as calculated paths for each actor (health, armor, ammo, weapon). The actor pathing is created automatically during the clustering process and can’t be manually edited. The decision-making system makes use of this data to create chains of items which are close to each other and can be taken while traversing along the path.

<img width="886" height="544" alt="image" src="https://github.com/user-attachments/assets/aa796699-e607-4a3f-9c42-ef792223532e" />

The last piece of information that the decision-making process needs is visibility. We emphasize the importance of being precalculated instead of raycasting it in real time which would take way more time and will heavily limit the actions that decision-making system can explore. The visibility preprocessing consists on raycasting every single node against the rest of nodes which will be stored only if they are visible. This way, the decision-making has faster accessibility to visibility information and depending on the map size it can take even more memory space than clustering pathing. For cluster pathfinding we only need to store the path to the other clusters in the map, whereas for visibility we store individually for each visible node. Since the difference is quite significant in terms of memory for loading, storing and accessing the data, it is important to analyze and perform optimizations. In the following picture, we have selected a node which is highlighted in red and it shows which nodes are not visible as transparent.

<img width="886" height="545" alt="image" src="https://github.com/user-attachments/assets/b4fa70b0-bcbd-4e92-b2e1-6d75ee0e734d" />

https://youtu.be/8L9V48MR_KU

Now we need to study the impact of this new waypoint system in terms on processing, memory and disk usage. We have serialized the result of the AI map processing which is the most optimal way for saving space and loading times, and for a relatively small sized map it has been created a 117MB file with the full map preprocessing, clustering, pathing and visibility simulations. There are always optimizations that we can come up to reduce its size but if we compare with nowadays videogames data size, it is acceptable. 
In order to load the file in memory, it will consume about 2.5 GB RAM which is very significant amount of memory, especially of how costly it can be for decision-making process to access visibility information. Additionally, we need to take into account that the decision-making process is an asynchronous process which uses all the cores for parallel simulations during the match. That is why optimization is crucial as it affects on the capacity for exploring as many actions as possible and, therefore, to make better decisions. 

* _**•	Decision-making phase**_. This phase encompasses an agent working on what to do next in three steps, this is commonly known as the sense-think-act cycle.

    - _Sensing_. The game agent must have information about the current state of the world to make good decisions and to create action upon those decisions. The game has partial observability which means that the environment is not fully visible, and each character only knows from what it can be seen, heard or predicted. We have implemented the agent’s self-awareness of the virtual environment in which we analyze information based on the agent’s current beliefs, what it can perceive through the stimulus interpreter i.e. collision events or audio feedback, and what agent guesses about the other agent’s intentions. 
All that information is represented in the following structs, which contain crucial information as when the items are going to be respawn and what the player is guessing about the state of the opponent (health, armor, weapons, etc.). As we have explained, the communication of the players view is asynchronous, so it is necessary to introduce synchronization mechanism such as mutex, to ensure that the decision-making asynchronous process and the AI agent process are updating the AI data correctly.

```cpp
struct PlayerGuessView
{
   bool isUpdated;

   PlayerData data;
   PlayerData simulation;

   //known game items and its respawning time in sec that the player is aware of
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

   //known items and its respawning time in sec that the player is aware of
   std::map<ActorId, float> gameItems;

   std::map<ActorId, PlayerGuessView> guessViews;
};
```
Modelling how the players predict the items’ availability or what is opponent’s state based on their perceptions and beliefs is a rather complicated task. For simplicity, we always take the outcome from the decision-making process to predict what the other player is going to do. This will be only updated to the player’s belief if it is outdated (in other words, it doesn’t have any other plan ongoing).  As it is right now, the decision-making guessings are not reliable enough for constantly updating guessing plans. That is the reason we have decided only to update a new plan when the old one is outdated which makes the character behave more stable. Of course, that is not ideal, and we need to implement a better prediction system. Overall, we need to create a more robust and intelligent system for accurate predictions that separates what the player is guessing about the other player and what we think that the other player is guessing about us. As we have shown, we have defined the required data structs and implemented two decision-making functions for both players guessing and players decision. However, the real-time restrictions won’t allow us to have them both executed, and so we have simplified the problem in one decision-making call in which we take the player’s decision and assign it to what the other player is guessing about us.
There are occasions in which perfect information is updated in the player’s belief which happens when the current beliefs don’t match with what is seen or perceived by the player. As well, for simplicity, both players have perfect information about the state of the items around the map. Again, that is not ideal, and it is mandatory to create a better prediction system based on perceptions and guessing rather than abusing of perfect information or using knowledge that the agent is not supposed to know since this will create disbelief on the NPCs intelligent behavior. Thus, it would be of great help to have assistant tools for visualizing and debugging purposes.
