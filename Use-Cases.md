# 1. General User

## 1.1. Action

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

**Goal:** If any inappropriate or irrelevant comment(s) is left, report the comment and the user to the admin.

**Precondition(s):**
* General user is logged in to the Telegram.
* General user starts a conversation with Chatbot.
* General user opens the Comment/Rating Interface.

**Steps:**
* General user shall be able to see comments of the other user's.
* General user shall be able to report a comment if he/she thinks that comment is inappropriate or irrelevant and also the user who leaves the comment.

**Postcondition(s):**
* Admin will get the report.

# 2. Admin User

## 2.1. Account Action

### 2.1.1. Login

**Actor(s):** Admin

**Goal:** Log in to the system to be authorized as administrator.

**Precondition(s):**
* User has a valid username-password pair.

**Steps:**
* User shall enter username.
* User shall enter password.
* User shall click the login button.

**Postcondition(s):**
* User will be logged in with admin rights.

### 2.1.2. Reset Password

**Actor(s):** Admin

**Goal:** Set a new password for the admin.

**Precondition(s):**
* User has a valid e-mail address that belongs to an admin user.

**Steps:**
* User shall enter e-mail address.
* User shall click the reset password button.
* The system shall check if the input e-mail address exists as an admin e-mail address.
	* If it does, an e-mail containing a link to reset the password shall be sent to the entered e-mail address.
	* If not, an error message shall be displayed.

**Postcondition(s):**
* Admin user has a new password.

### 2.1.3. Sign Up

**Actor(s):** Admin

**Goal:** Sign up a new admin to the system.

**Precondition(s):**
* User has a valid e-mail address.

**Steps:**
* User shall select a username.
* User shall select a password.
* User shall re-enter the selected password.
	* If the two passwords do not match, the system shall display an error message.
* User shall enter an e-mail address.
	* If the entered string does not comply with the e-mail format, the system shall display an error message.
* User shall click the sign up button.
* An e-mail containing the account activation link shall be sent to the given e-mail address.

**Postcondition(s):**
* User has an admin account.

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

### 2.3.1. View all general users' ratings for a book

**Actor(s):** Admin user

**Goal:** View all ratings

**Precondition(s):**
* Admin user is logged in to the system.
* Admin user browses the books.

**Steps:**
* Admin user shall select a specific book.
* Admin user shall choose to view the ratings of that specific book.

**Postcondition(s):**
* System shows the ratings of the book.

### 2.3.2. View all general users' comments for a book

**Actor(s):** Admin user

**Goal:** Check if there are any inappropriate or irrelevant comments

**Precondition(s):**
* Admin user is logged in to the system.
* Admin user browses the books.

**Steps:**
* Admin user shall select a specific book.
* Admin user shall choose to view the comments of that specific book.

**Postcondition(s):**
* System shows the comments of the book.
* Admin user shall take action for the comments if it is necessary.

### 2.3.3. View reports of comments and general users

**Actor(s):** Admin user

**Goal:** If any inappropriate or irrelevant comment(s) or general user(s) is left, be informed about them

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

### 2.3.4. Flag comments and general users

**Actor(s):** Admin user

**Goal:** Marking comment(s) and general user(s) to remind a later action or to emphasize an attribute of them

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
  * User with lots of useful contributions
  * User with harmful contributions (User that writes inappropriate or irrelevant comments)
  * User to be deleted soon (Delete the user if the harmful action continues)

**Postcondition(s):**
* System sets the flags.

### 2.3.5. Delete comments

**Actor(s):** Admin user

**Goal:** Delete comments if they are inappropriate or irrelevant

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

### 2.3.6. Suspend general users

**Actor(s):** Admin user

**Goal:** Suspend general users who continuously do inappropiate comments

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
* System shall prevent the user from logging in again with another acoount.