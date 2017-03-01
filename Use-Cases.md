### 1. Adding New Node
**Actor(s):** Admin

**Goal:** Adding a new node to a conversation graph.

**Precondition(s):**
* Admin is logged in to the Conversation Graph Editor and viewing an existing project.

**Steps:**
* Admin may set the new node as start node.
* Admin may set the new node as finish node.
* Admin shall set a label for the new node.

**Postcondition(s):**
* System creates the node with the properties defined by admin.

### 2. Adding New Edge
**Actor(s):** Admin

**Goal:** Adding a new edge to a conversation graph.

**Precondition(s):**
* Admin is logged in to the Conversation Graph Editor and viewing an existing project.

**Steps:**
* Admin shall select existing two nodes in order to set the edge between them.
 * Admin shall choose the node new edge will start from.
 * Admin shall choose the node new edge will point to.
* Admin shall set one or more input messages which will trigger the edge when the conversation is on the node specified as FROM node for the edge.
* Admin shall set an output message for the available input messages which will be texted when the edge is triggered.

**Postcondition(s):**
* System creates the edge with the properties defined by admin.
* System places the edge between the nodes specified in the conversation graph.