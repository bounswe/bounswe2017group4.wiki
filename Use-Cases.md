# 1. General User

## 1.1. Action

## 1.1.1. Search for a book

**Actor(s):** General user

**Goal:** Search for a book by providing a/multiple search criteria/s to the chatbot.

**Precondition(s):**
* General user is logged in to the Telegram and starts a conversation with Chatbot.

**Steps:**
* Chatbot shall ask whether the user wants to search for a book or rate/label/comment one.
* General user shall initiate searching by providing a search criteria from the possible choices such as price, author, title, genre, subject, keyword, publisher, publishing date, number of pages, language, ratings, ISBN/ISSN.

**Postcondition(s):**
* Chatbot performs the search and returns the most rated result.

## 1.1.2. Rate a book

**Actor(s):** General user

**Goal:** Rate a book by giving a rating between 0-5.

**Precondition(s):**
* General user is logged in to the Telegram and initiates a conversation with Chatbot.

**Steps:**
* Chatbot shall ask whether the user wants to search for a book or rate/label/comment one.
* General user shall ask for rating a book.
* Chatbot shall demand a book name to rate.
* General user shall type in the book name.
* Chatbot shall find the book and presents ratingbar.

**Postcondition(s):**
* General user rates the content.

## 1.1.3. Comment on a book

**Actor(s):** General user

**Goal:** Leave comments about a book.

**Precondition(s):**
* General user is logged in to the Telegram and initiates a conversation with Chatbot.

**Steps:**
* Chatbot shall ask whether the user wants to search for a book or rate/label/comment one.
* General user shall ask for leaving a comment.
* Chatbot shall demand a book name to comment on.
* General user shall type in the book name.
* Chatbot shall find the book and displays the comment box.

**Postcondition(s):**
* User leaves a comment.

## 1.1.4. Label a book

**Actor(s):** General user

**Goal:** Label a book.

**Precondition(s):**
* General user is logged in to the Telegram and initiates a conversation with Chatbot.

**Steps:**
* Chatbot shall ask whether the user wants to search for a book or rate/label/comment one.
* General user shall ask for labelling a book.
* Chatbot shall demand a book name to label.
* General user shall type in the book name.
* Chatbot shall find the book and ask for the label.

**Postcondition(s):**
* User labels the book.

## 1.2. Interaction

### 1.2.1. View other general users' ratings for a book

**Actor(s):** General user

**Goal:** See ratings of the searched book to have an idea about the book.

**Precondition(s):**
* General user is logged in to the Telegram.
* General user starts a conversation with Chatbot.

**Steps:**
* General user shall ask Chatbot to show a specific book(s) or to filter books according to wanted criteria.
* General user shall ask chatbot to show the rating of the chosen book(s).

**Postcondition(s):**
* Chatbot shows the ratings of the book(s).

### 1.2.2. View other general users' comments for a book

**Actor(s):** General user

**Goal:** See comments of the searched book to have an idea about the book.

**Precondition(s):**
* General user is logged in to the Telegram.
* General user starts a conversation with Chatbot.

**Steps:**
* General user shall ask Chatbot to show a specific book(s) or to filter books according to wanted criteria.
* General user shall ask chatbot to show the comments about the chosen book(s).

**Postcondition(s):**
* Chatbot shows the comments of the book(s).

### 1.2.3. Report comment(s)/user(s)

**Actor(s):** General user

**Goal:** If any inappropriate or irrelevant comment(s) is left, report the comment and the user to the admin user.

**Precondition(s):**
* General user is logged in to the Telegram.
* General user starts a conversation with Chatbot.
* General user opens the Comment/Rating Interface.

**Steps:**
* General user shall be able to see comments of the other user's.
* General user shall be able to report a comment if he/she thinks that comment is inappropriate or irrelevant and also the user who leaves the comment.

**Postcondition(s):**
* System sends reports to admin users.

### 1.2.4. Flag comment(s)/user(s)

**Actor(s):** General user

**Goal:** If the user sees fit, flag other general users and/or their comments about a book.

**Precondition(s):**
* General user is logged in to the Telegram.
* General user starts a conversation with Chatbot.
* General user opens the Comment/Rating Interface.

**Steps:**
* General user shall be able to see comments of the other users.
* General user shall choose a flag:
  * Useful comment
  * Very detailed comment (Comment to be read later)
  * Comment contains some spoilers
  * Irrelevant comment
  * Inappropriate comment (Comment that contains inappropriate words)
  * User that has some interests similar to mine
  * New/inexperienced user
  * General user with lots of useful contributions
  * General user with harmful contributions (General user who continuously writes inappropriate or irrelevant comments)

**Postcondition(s):**
* System sets the flags.

### 1.2.5. Block other user(s)

**Actor(s):** General user

**Goal:** If the user sees fit, block other general user(s).

**Precondition(s):**
* General user is logged in to the Telegram.
* General user starts a conversation with Chatbot.
* General user opens the Comment/Rating Interface.

**Steps:**
* General user shall be able to see comments of the other users.
* General user shall be able to block a user if he/she thinks that the user leaves an inappropriate or irrelevant comment.

**Postcondition(s):**
* System will block the user(s).

# 2. Admin User

## 2.1. Account Action

### 2.1.1. Login

**Actor(s):** Admin user

**Goal:** Log in to the system with admin user rights.

**Precondition(s):**
* Admin user has a valid username-password pair.

**Steps:**
* Admin user shall enter username.
* Admin user shall enter password.
* Admin user shall click the login button.

**Postcondition(s):**
* System logs in the user with admin user rights.

### 2.1.2. Reset Password

**Actor(s):** Admin user

**Goal:** Set a new password for the admin user.

**Precondition(s):**
* Admin user has an appropriate e-mail address.

**Steps:**
* Admin user shall enter e-mail address.
* Admin user shall click the reset password button.
* The system shall check if the input e-mail address exists as an admin user e-mail address.
	* If it does, an e-mail containing a link to reset the password shall be sent to the entered e-mail address.
	* If not, an error message shall be displayed.

**Postcondition(s):**
* System gives admin user a new password.

### 2.1.3. Sign Up

**Actor(s):** Admin user

**Goal:** Sign up a new admin user to the system.

**Precondition(s):**
* User has a valid e-mail address.

**Steps:**
* User shall select a username.
* User shall select a password.
  * User's password shall be at least 9 characters long.
  * User's password shall contain at least three of the following characters at least three times
    * Uppercase letter
    * Lowercase letter
    * Number
    * Non-alphanumeric character
* User shall re-enter the selected password.
	* If the two passwords do not match, the system shall display an error message.
* User shall enter an e-mail address.
	* If the entered string does not comply with the e-mail format, the system shall display an error message.
* User shall click the sign up button.
* An e-mail containing the account activation link shall be sent to the given e-mail address.

**Postcondition(s):**
* System gives user an admin user account.

## 2.2. Action

## 2.2.1. Conversation Graph

### 2.2.1.1. Adding New Node

**Actor(s):** Admin user

**Goal:** Adding a new node to a conversation graph.

**Precondition(s):**
* Admin user is logged in to the Conversation Graph Editor and viewing an existing project.

**Steps:**
* Admin user may set the new node as start node.
* Admin user may set the new node as finish node.
* Admin user shall set a name for the new node.
* Admin user may add an outgoing edge to an existing node or to a new node.
* Admin user may add comments to the new node.
* Admin user may set a label for the new node.

**Postcondition(s):**
* System creates the node with the properties defined by admin user.

### 2.2.1.2. Adding New Edge

**Actor(s):** Admin user

**Goal:** Adding a new edge to a conversation graph.

**Precondition(s):**
* Admin user is logged in to the Conversation Graph Editor and viewing an existing project.

**Steps:**
* Admin user may set a label for the new edge.
* Admin user may select existing two nodes in order to set the edge between them.
 * Admin user shall choose the node new edge will start from.
 * Admin user shall choose the node new edge will point to.
* Admin user shall set one or more input messages which will trigger the edge when the conversation is on the node specified as FROM node for the edge.
* Admin user may set a label for the input messages.
* Admin user shall set an output message for the available input messages which will be texted when the edge is triggered.
* Admin user may set accessible variables for the new edge.
* Admin user may set actions for the new edge.

**Postcondition(s):**
* System creates the edge with the properties defined by admin user.
* System places the edge between the nodes specified in the conversation graph.

### 2.2.1.3. Editing Node

**Actor(s):** Admin user

**Goal:** Editing an existing node in the conversation graph.

**Precondition(s):**
* Admin user is logged in to the Conversation Graph Editor and viewing an existing project.
* There exists at least one node in the conversation graph.

**Steps:**
* Admin user may change whether node is a start node.
* Admin user may change whether node is a finish node.
* Admin user may change node's name.
* Admin user may add an outgoing edge to an existing or to a new node.
* Admin user may edit comments belong to node.
* Admin user may change node's label.

**Postcondition(s):**
*System gets the node updated with the newest settings.

### 2.2.1.4 Editing Edge

**Actor(s):** Admin user

**Goal:** Editing an existing edge in the conversation graph.

**Precondition(s):**
* Admin user is logged in to the Conversation Graph Editor and viewing an existing project.
* There exists at least one edge in the conversation graph.

**Steps:**
* Admin user may change the label of edge.
* Admin user may change the node edge points to.
* Admin user may change the node edge starts from.
* Admin user may change the label of input messages of edge.
* Admin user may edit existing input messages and/or add new input messages of edge.
* Admin user may change the output message of edge.
* Admin user may edit the comments of edge.
* Admin user may change the accessible variables of edge.
* Admin user may change the actions of edge.

**Postcondition(s):**
* System gets the edge updated with the newest settings.

### 2.2.1.5. Deleting Node

**Actor(s):** Admin user

**Goal:** Deleting an existing node in the conversation graph.

**Precondition(s):**
* Admin user is logged in to the Conversation Graph Editor and viewing an existing project.
* There exists at least one node in the conversation graph.

**Steps:**
* Admin user may choose an node to delete.

**Postcondition(s):**
* System removes the chosen node from the conversation graph.

### 2.2.1.6. Deleting Edge

**Actor(s):** Admin user

**Goal:** Deleting an existing edge in the conversation graph.

**Precondition(s):**
* Admin user is logged in to the Conversation Graph Editor and viewing an existing project.
* There exists at least one edge in the conversation graph.

**Steps:**
* Admin user may choose a edge to delete.

**Postcondition(s):**
* System removes the chosen edge from the conversation graph.

## 2.2.2. Filter

### 2.2.2.1. Adding New Filter

**Actor(s):** Admin user

**Goal:** Adding a new filter for searching books.

**Precondition(s):**
* Admin user is logged in to the Conversation Graph Editor and viewing an existing project.

**Steps:**
* Admin user shall select a new filter.
* Admin user shall select a filter from filters list.

**Postcondition(s):**
* System adds the filter as a valid condition.

## 2.2.3. Shut Down

**Actor(s):** Admin user

**Goal:** Shutting down the whole system.

**Precondition(s):**
* Admin user is logged in to the system.

**Steps:**
* Admin user shall click the "shut down the system" button.
* Admin user shall respond as "Yes" to pop up asks if admin is sure.

**Postcondition(s):**
* System shuts down until admin user opens it.
* System becomes unvisible to general users.

## 2.3. Interaction

### 2.3.1. View all general users

**Actor(s):** Admin user

**Goal:** View all general user profiles and their information.

**Precondition(s):**
* Admin user is logged in to the system.
* Admin user browses the general users.

**Steps:**
* Admin user shall select a specific general user.
* Admin user shall select which information to view
  * General profile information
  * All books which are searched, viewed and read by that specific general user
  * All ratings and comments of that specific general user
  * All reports of that specific general user and its comments
  * All flags of that specific general user and its comments
  * All comments of that specific general user which are deleted
  * All account suspensions of that specific general user

**Postcondition(s):**
* System shows that specific general user's profile and its information.

### 2.3.2. View all general users' ratings for a book

**Actor(s):** Admin user

**Goal:** View all ratings.

**Precondition(s):**
* Admin user is logged in to the system.
* Admin user browses the books.

**Steps:**
* Admin user shall select a specific book.
* Admin user shall choose to view the ratings of that specific book.

**Postcondition(s):**
* System shows the ratings of the book.

### 2.3.3. View all general users' comments for a book

**Actor(s):** Admin user

**Goal:** Check if there are any inappropriate or irrelevant comments.

**Precondition(s):**
* Admin user is logged in to the system.
* Admin user browses the books.

**Steps:**
* Admin user shall select a specific book.
* Admin user shall choose to view the comments of that specific book.

**Postcondition(s):**
* System shows the comments of the book.
* Admin user shall take action for the comments if it is necessary.

### 2.3.4. View reports of comments and general users

**Actor(s):** Admin user

**Goal:** If any inappropriate or irrelevant comment(s) or general user(s) is left, be informed about them.

**Precondition(s):**
* Admin user is logged in to the system.
* Admin user browses the books.

**Steps:**
* Admin user shall select a specific book.
* Admin user shall choose to view the comments of that specific book.
* Admin user shall choose to view the reports of a specific comment or a general user.

**Postcondition(s):**
* System shows the reports.
* Admin user shall take action for the reports if it is necessary.

### 2.3.5. Flag comments and general users

**Actor(s):** Admin user

**Goal:** Marking comment(s) and general user(s) to remind a later action or to emphasize an attribute of them.

**Precondition(s):**
* Admin user is logged in to the system.
* Admin user browses the books.

**Steps:**
* Admin user shall select a specific book.
* Admin user shall choose to view the comments of that specific book.
* Admin user shall choose to flag a specific comment or a general user.
* Admin user shall choose a flag type
  * Irrelevant comment
  * Inappropriate comment (Comment that contains inappropriate words)
  * New/inexperienced user
  * General user with lots of useful contributions
  * General user with harmful contributions (General user who continuously writes inappropriate or irrelevant comments)
  * General user to be deleted soon (Delete the user if the harmful action continues)

**Postcondition(s):**
* System sets the flags.

### 2.3.6. Delete comments

**Actor(s):** Admin user

**Goal:** Delete comments if they are inappropriate or irrelevant.

**Precondition(s):**
* Admin user is logged in to the system.
* Admin user browses the books.

**Steps:**
* Admin user shall select a specific book.
* Admin user shall choose to view the comments of that specific book.
* Admin user shall decide which comments are to be deleted by
	* Reading the comment
	* Types of flags of that specific comment and the general user who wrote that comment

**Postcondition(s):**
* System deletes the comments.

### 2.3.7. Suspend general users

**Actor(s):** Admin user

**Goal:** Suspend general users who continuously write inappropriate or irrelevant comments.

**Precondition(s):**
* Admin user is logged in to the system.
* Admin user browses the books.

**Steps:**
* Admin user shall select a specific book.
* Admin user shall choose to view the comments of that specific book.
* Admin user shall decide which users are to be suspended and how long will they be suspended by
	* Reading their comments
	* Types of flags that they and their comments have

**Postcondition(s):**
* System suspends the account of that specific general user for the specified period.
* System shall prevent the user from logging in again with another account.