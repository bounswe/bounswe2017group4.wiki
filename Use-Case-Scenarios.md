## Scenario #1

* **Actor**: Kevin (A user who is registered to Telegram)
* **Goal**: Comment on a desired book.
* **Actions**: 
 1. Kevin is a sociology student who loves reading books related to cognitive sociology.
 2. Kevin wants to leave a comment on "Social Mindscapes" by Eviatar Zerubavel so that people sees his comment and are eager to read the book.
 3. Kevin starts a conversation with Chatbot.
 4. Kevin asks the Chatbot to search the book "Social Mindscapes".
 5. Kevin asks the Chatbot to open the comment section of the book.
 6. Kevin leaves a comment on the book.

* **Postconditions**:
 * Kevin reaches his goal and thanks to his comment, now more people want to read the book.

## Scenario #2

* **Actor**: Hande (A user who is registered to Telegram)
* **Goal**: See the rating of a book.
* **Actions**: 
 1. Hande wants to buy a book named "Farkındalık" by Osho.
 2. Hande wants to see the rating of the book before buying it.
 3. Hande opens Chatbot.
 4. Hande asks the Chatbot to search the book "Farkındalık".
 5. Hande asks the Chatbot to show the rating of the book.

* **Postconditions**:
 * Hande decides to buy the book immediately after seeing the rating of the book.

## Scenerio #3

* **Actor**: Admin user
* **Goal**: Adding a specific response for the chat bot.
* **Actions**:
 1. Admin user wants chat bot to reply specifically.
 2. Admin user wants chat bot to say "Hello Emre!" when user texts "Hi, I am Emre." or "Hello, I am Emre".
 3. Admin user logs in to Conversation Graph Editor.
 4. Admin user adds a new node or edits an existing node.
 5. Admin user adds input messages "Hi, I am $name." and "Hello, I am $name.".
 6. Admin user adds output message "Hello $name!".

* **Postconditions**:
 * System updates the conditions.
 * Whenever a user texts as "Hi/Hello, I am X", chat bot will reply as "Hello X!".