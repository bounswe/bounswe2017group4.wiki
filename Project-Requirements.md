# Glossary
**action:** Set of rules that are defined by admin to generate an output in conversation graph editor by using API calls.
 
**active node:** The node that user resides in the conversation graph at any moment. 

**admin/administrator:**  A user who has rights to change conversation graph and manage the interface of comments and ratings.

**chatbot/bot:** A computer program which communicates with people via Telegram.

**chit-chat:** A set of questions chatbot asks to the users to learn about their interests. 
                        
**cyclic:** Type of the conversation graph which means that from any active node there can be edges to former nodes.

**conversation graph:** A graph which shows the whole conversation between the user and the chatbot.

**edge:**  Represents what actions should be taken when certain input is given by the user.

**flag:** A sign which represents the users' feelings and can be left other users or their comments.

**generic user:**  A user which communicates with chatbot via Telegram.

**node:**  Represents states in the conversation.

**start node:**  The start state of the conversation.

**finish node:** The last states of the conversation.

**respond:**  The action of chatbot reply to user.

**store:**  Saving a variable so that variable can be used again later.

**template:**  general template of each sentences expected from user.

**unidirectional:**  The type of edges of the conversation graph which means that the flow of the conversation is
moving in a single direction.

**variable:**  holds values in templates. ex: My name is $X. $X is the variable.

 
 
# Requirements
### 1. Functional Requirements
    1.1. User Requirements
        1.1.1. Generic User
            1.1.1.1. Generic user shall be able to filter books according to the following criteria
                1.1.1.1.1. Generic user shall be able to select an interval about price.
                1.1.1.1.2. Generic user shall be able to select a specific author.
                1.1.1.1.3. Generic user shall be able to select a specific title.
                1.1.1.1.4. Generic user shall be able to select a specific genre.
                1.1.1.1.5. Generic user shall be able to select a specific subject.
                1.1.1.1.6. Generic user shall be able to select a specific keyword.
                1.1.1.1.7. Generic user shall be able to select a specific publisher.
                1.1.1.1.8. Generic user shall be able to select an interval about publishing date.
                1.1.1.1.9. Generic user shall be able to select an interval about total number of pages the book should have.
                1.1.1.1.10. Generic user shall be able to select a specific language.
                1.1.1.1.11. Generic user shall be able to select an interval about ratings.
                1.1.1.1.12. Generic user shall be able to select a specific book by entering the ISBN / ISSN of the book.
            1.1.1.2. Generic user shall view books which are sorted by
                1.1.1.2.1. Classification Type
                1.1.1.2.2. Category that the user selected
            1.1.1.3. Generic user shall be able to label books.
            1.1.1.4. Generic user shall be able to rate books.
            1.1.1.5. Generic user shall be able to view other users' ratings.
            1.1.1.6. Generic user shall be able to write comments for books.
            1.1.1.7. Generic user shall be able to view other users' comments.
            1.1.1.8. Generic user shall be able to get recommendations about books from ChatBot.
            1.1.1.9. Generic user shall be able to report comments and users.
            1.1.1.10. Generic user shall be able to flag comments and users.
            1.1.1.11. Generic user shall be able to get the link from Amazon to buy a book 
            1.1.1.12. Generic user shall be able to view her/his all comments.
            1.1.1.12. Generic user shall be able to comment anonymously or publicly which way she/he desires
            1.1.1.13. Generic user shall be able to skip chit-chat 
        1.1.2. Admin User
            1.1.2.1. Admin user shall be able to use Conversation Graph Editor Panel (CGEP)
                1.1.2.1.1. Admin user shall add new nodes to graph.
                    1.1.2.1.1.1. Admin user shall be able to set START node.
                    1.1.2.1.1.2. Admin user shall be able to add labels to nodes.
                    1.1.2.1.1.3. Admin user shall be able to set FINISH nodes.
                1.1.2.1.2. Admin user shall add edges between nodes.
                    1.1.2.1.2.1. Admin user shall edit "in" and "out" parts of the edge.
                        1.1.2.1.2.1.1. Admin user shall be able to set the template it expects from user input for "in" part.
                            1.1.2.1.2.1.1.1. Admin user shall be able to add variables to templates.
                            1.1.2.1.2.1.1.2. Admin user shall be able to add more than one "in" part to represent the other possible ways of saying a statement.
                            1.1.2.1.2.1.1.3. Admin user shall be able to use empty template for "in" part.
                        1.1.2.1.2.1.2. Admin user shall be able to set "out" to set the respond of the chatbot.
                        1.1.2.1.2.1.3. Admin user shall be able to connect a node to more than one node with edges.
                        1.1.2.1.2.1.4. Admin user shall be able to use variables in "in" part to fetch values from input.
                        1.1.2.1.2.1.5. Admin user shall be able to use stored variables in "out" part for respond.
            1.1.2.2. Admin user shall have a specific password to enter the system.
            1.1.2.3. Admin user shall be able to view each generic user's profile.
            1.1.2.4. Admin user shall be able to view each generic user's comment and rating for each book.
            1.1.2.5. Admin user shall be able to view reports of comments and users.
            1.1.2.6. Admin user shall be able to flag comments and users.
            1.1.2.7. Admin user shall be able to remove inappropiate comments.
            1.1.2.8. Admin user shall be able to suspend generic users who continuously do inappropiate comments.
            1.1.2.9. Admin user shall be able to shut down the system if the system is under attack.
    1.2. System Requirements
        1.2.1. ChatBot shall communicate with the user via Telegram.
        1.2.2. ChatBot shall communicate with the user in a natural language.
        1.2.3. System shall have 2 databases:
            1.2.3.1. Conversation Graph DB shall keep data of templates which are responses to user's input.
            1.2.3.2. User Information DB shall keep data of user's search history.
        1.2.4. Understanding the conversation
            1.2.4.1. System shall search through the graph and find match to given conversation.
            1.2.4.2. System shall be able to backtrack through the conversation graph when necessary.
        1.2.5. System shall use Google Books API to search books.
        1.2.6. System shall use Telegram API to communicate with user.
        1.2.7. Requirements of Conversation Graph Editor Panel (CGEP)
            1.2.7.1. System shall store variables that are created in "in" part of the edge and enable to use variables in "out" part later.
            1.2.7.2. System shall be able to send variables to an API.
            1.2.7.3. System shall be able to retrieve information from API.
            1.2.7.4. System shall be able to use retrieved information to generate output.
        1.2.8. Chatbot shall do chit-chat to learn user's interests.

### 2.	Non-Functional Requirements
    2.1. Accessibility
        2.1.1. The system should be able to do text-to-speech conversion.
        2.1.2. The system should be able to do speech-to-text conversion.
    2.2. Adaptability
        2.2.1. The system shall adapt its recommendation behavior to the user.
    2.3. Availability
        2.3.1. System's uptime shall be over 99%.
        2.3.2. Principal database shall have a mirror.
            2.3.2.1. Mirroring mode shall be synchronous.
            2.3.2.2. Automatic failover shall be enabled.
            2.3.2.3. A witness server shall be present.
    2.4. Compatibility
        2.4.1 System shall be compatible with Windows, Linux, MacOS, Android and iOS.
            2.4.1.1 System shall work on Android 4.2 or higher versions.
            2.4.1.2 System shall work on iOS 9 or higher versions.
            2.4.1.3 System shall work on Windows XP or higher versions.
            2.4.1.4 System shall work on MacOS 10.4 or higher versions.
    2.5. Efficiency
        2.5.1. Space efficiency
            2.5.1.1. Database backups older than 30 days shall be deleted.
    2.6. Extensibility
        2.6.1. The system shall be able to be extended by new conversation templates.
    2.7. Data Recoverability
        2.7.1. In the case of a failure, potential data loss shall be no more than most recent 15 minutes of transactions.
            2.7.1.1. A full backup shall be taken every 8 hours.
            2.7.1.2. A differential backup shall be taken every 45 minutes.
            2.7.1.3. A transaction log backup shall be taken every 15 minutes.
        2.7.2. Deleted data shall be recoverable for 30 days.
    2.8. Responsiveness
        2.8.1. System's response time shall be no longer than 10 seconds.
    2.9. Ubiquity
        2.9.1. The system should run on Web, PCs, smart phones and smart watches.
    2.10. Conversation Graph Editor Panel
        2.10.1. Graphs that are created in CGEP shall be cyclic.
        2.10.2. Edges in graph shall be unidirectional.
    2.11. Security
        2.11.1. User's account shall be protected with an encryption code.
            2.11.1.1. Passwords shall be stored as MD5 hashes.
        2.11.2. User shall have a password to login.
            2.11.2.1. User's password shall be at least 9 characters long.
            2.11.2.2. User's password shall contain at least three of the following characters at least three times
                2.11.2.2.1. Uppercase letter
                2.11.2.2.2. Lowercase letter
                2.11.2.2.3. Number
                2.11.2.2.4. Non-alphanumeric character
    2.12. Privacy
        2.12.1. The system shall ask for user's permission on sharing her own private data via a privacy policy agreement.