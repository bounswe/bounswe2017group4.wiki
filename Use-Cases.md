# 1. General User

## 1.1. Action

## 1.2. Interaction

### 1.2.1. See rating of a book
**Actor(s):** General user

**Goal:** See rating of the searched book to give an idea about the book.

**Precondition(s):**
* General user is logged in to the Telegram.
* General user starts a conversation with Chatbot.

**Steps:**
* General user shall ask Chatbot to show a specific book(s) or to filter books according to wanted criteria(s).
* General user shall ask chatbot to show the rating of the chosen book(s).

**Postcondition(s):**
* Chatbot shows the rating of the book(s).

### 1.2.2. See comments about a book
**Actor(s):** General user

**Goal:** See comments of the searched book to give an idea about the book.

**Precondition(s):**
* General user is logged in to the Telegram.
* General user starts a conversation with Chatbot.

**Steps:**
* General user shall ask Chatbot to show a specific book(s) or to filter books according to wanted criteria(s).
* General user shall ask chatbot to show the comments about the chosen book(s).

**Postcondition(s):**
* Chatbot shows the comments of the book(s).

### 1.2.3. Report comment/user
**Actor(s):** General user

**Goal:** If any inappropriate comment(s) is left, report the comment and user to the admin.

**Precondition(s):**
* General user is logged in to the Telegram.
* General user starts a conversation with Chatbot.
* General user opens the Comment/Rating Interface.

**Steps:**
* General user shall be able to see comments of the other user's.
* General user shall be able to report a comment if he/she thinks that comment is inappropriate and also the user who leaves the comment. 

**Postcondition(s):**
* Admin will get the report.

# 2. Admin User

## 2.1. Account Action

## 2.2. Conversation Graph

### 2.2.1. Adding New Node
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

### 2.2.2. Adding New Edge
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



## 2.3. Interaction




