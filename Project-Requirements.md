### 1. Functional Requirements
    1.1.	User Requirements
        1.1.1.	User shall communicate with ChatBot via Telegram.
        1.1.2.	User shall communicate with ChatBot in a natural language.
        1.1.3.	User shall find books according to some information.
            1.1.3.1.	User shall filter the books according to:
                1.1.3.1.1.	Price
                1.1.3.1.2.	Author
                1.1.3.1.3.	Title
                1.1.3.1.4.	Genre
                1.1.3.1.5.	Subject
                1.1.3.1.6.	Keyword
                1.1.3.1.7.	Publisher
                1.1.3.1.8.	Year
                1.1.3.1.9.	Total Pages
                1.1.3.1.10.	Language
                1.1.3.1.11.	Rating
                1.1.3.1.12.	ISBN / ISSN
        1.1.4.	User shall see the books sorted by:
             1.1.4.1.	Classification Type
             1.1.4.2.	Category that the user selected
        1.1.5.	User shall be able to rate books.
        1.1.6.	User shall be able to write comments about books.
        1.1.7.	ChatBot should recommend books to user.
    1.2.	System Requirements
        1.2.1.	It shall have 2 databases:
             1.2.1.1.	Conversation Graph
             1.2.1.2.	User Information
        1.2.2.	It shall understand the conversation.
             1.2.2.1.	It shall search through the graph and find match to given conversation.
             1.2.2.2.	It shall be able to backtrack through the conversation graph when necessary.
        1.2.3.	It shall use Google Books or some other book API.
        1.2.4.	It shall use Telegram API.	
### 2.	Non-Functional Requirements
    2.1.	It shall be efficient.