### 1. Functional Requirements
    1.1.	User Requirements
        1.1.1.	User shall filter books according to the following criteria:
            1.1.1.1.	User shall select an interval about price.
            1.1.1.2.	User shall select a specific author.
            1.1.1.3.	User shall select a specific title.
            1.1.1.4.	User shall select a specific genre.
            1.1.1.5.	User shall select a specific subject.
            1.1.1.6.	User shall select a specific keyword.
            1.1.1.7.	User shall select a specific publisher.
            1.1.1.8.	User shall select an interval about publishing date.
            1.1.1.9.	User shall select an interval about total number of pages the book should have.
            1.1.1.10.	User shall select a specific language.
            1.1.1.11.	User shall select an interval about ratings.
            1.1.1.12.	User shall select a specific book by entering the ISBN / ISSN of the book.
        1.1.2.	User shall view books which are sorted by:
             1.1.2.1.	Classification Type
             1.1.2.2.	Category that the user selected
        1.1.3.	User shall be able to rate books.
        1.1.4. 	User shall be able to write comments on books.
        1.1.5.	User should be able to get recommendations about books from ChatBot.
    1.2.	System Requirements
        1.2.1.	ChatBot shall communicate with the user via Telegram.
        1.2.2.	ChatBot shall communicate with the user in a natural language.
        1.2.3.	System shall have 2 databases:
             1.2.3.1.	Conversation Graph DB shall keep data of templates which are responses to user's input.
             1.2.3.2.	User Information DB shall keep data of user's search history.
        1.2.4.	Understanding the conversation:
             1.2.4.1.	System shall search through the graph and find match to given conversation.
             1.2.4.2.	System shall be able to backtrack through the conversation graph when necessary.
        1.2.5.	System shall use Google Books API to search books.
        1.2.6.	System shall use Telegram API to communicate with user.
    1.3.	Conversation Graph(CG) Requirements
        1.3.1.  Graph
            1.3.1.1.  CG shall have nodes
                1.3.1.1.1.	User shall be able to add new nodes
                1.3.1.1.2.	CG shall start from START NODE
                1.3.1.1.3.	User shall be able to add labels to nodes
                1.3.1.1.4.	There has to be exactly one ACTIVE NODE at anytime
                1.3.1.1.5.	Nodes shall be able to connected to more than one node with edges
            1.3.1.2.  CG shall have edges
                1.3.1.2.1.  Edges shall make connection between nodes
                1.3.1.2.2.	Edges shall be unidirectional
                1.3.1.2.3.  Edges shall have two parts, named "in" and "out"
                1.3.1.2.4.  "In" part shall represent the template it expects to match with the user input
                    1.3.1.2.4.1  Admin shall be able to define templates
                    1.3.1.2.4.2  Templates shall be able to have variables
                1.3.1.2.5.	An edge shall be able to have more than one "in" part that represents the other possible ways of saying the same statement
                1.3.1.2.6.	"In" part shall be able to empty
                1.3.1.2.7.  "Out" part shall represent the respond to the user
            1.3.1.3.  CG shall be able to cyclic
        1.3.2.  Usage
            1.3.2.1  Program shall be used by admin only
            1.3.2.2  Admin shall be able to add and edit nodes, edges, "in" and "out" parts
        1.3.3.  Variable
            1.3.3.1  Program shall be able to extract values from input
                1.3.3.1.1. Program shall create variables
                    1.3.3.1.1.1.  Program shall create variables with different names
                    1.3.3.1.1.2.  Variables shall save extracted values
                1.3.3.1.2.  Program shall be able to assign values to variables from input
                    1.3.3.1.2.1.  Any "Out" part shall be able to use saved variables to respond
        1.3.4.  API Call
            1.3.4.1.  Program shall be able to formulate API calls
                1.3.4.1.2.  Program shall be able to send variables to an API
                1.3.4.1.3.  Program shall be able to retrieve information from API
                1.3.4.1.4.  Program shall be able to use retrieved information to generate output

### 2.	Non-Functional Requirements
    2.1. Accessibility
        2.1.1. The system should be able to do text-to-speech conversion
        2.1.2. The system should be able to do speech-to-text conversion
    2.2. Adaptability
        2.2.1. The system shall adapt its recommendation behavior to the user.
    2.3. Availability
        2.3.1. System's uptime shall be over 0.9.
        2.3.2. Principal database shall have a mirror.
            2.3.2.1. Mirroring mode shall be synchronous.
            2.3.2.2. Automatic failover shall be enabled.
            2.3.2.3. A witness server shall be present.
    2.4. Compatibility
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
        2.9.1. The system should run on smart phones and smart watches.
    2.10 Security
        2.10.1 User's account shall be protected with an encryption code.
        2.10.2 User shall have a password to login.
            2.10.2.1 User's password shall be at least 8 characters long.
            2.10.2.2 User's password shall have at least 1 capital letter and 1 numeric character.
