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
