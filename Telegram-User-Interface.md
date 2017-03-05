## Chatbot Opening
 
When a user opens a conversation page Chatbot welcomes the user and tells what it is useful for.
 
![Chatbot Opening](https://github.com/bounswe/bounswe2017group4/blob/master/Telegram%20User%20Interface%20Opening.jpeg)
 
## Conversation
 
Chatbot tries to find a book for the user and in order to do that it asks some question for filtering books. All conversation happens in natural language.
 
[Chatbot Conversation](https://github.com/bounswe/bounswe2017group4/blob/master/Telegram%20UI%20Conversation.jpeg)
![Chatbot Conversation](https://github.com/bounswe/bounswe2017group4/blob/master/Telegram%20UI%20Opening%20and%20Conversation%20Mobile.jpg)
 
## Recommendation
 
As the conversation goes on when the user wants Chatbot to show him/her books, Chatbot shows at most 10 books that fits all the criterias.
 
![Chatbot Recommendation](https://github.com/bounswe/bounswe2017group4/blob/master/Telegram%20UI%20Recommendation.jpeg)

![Chatbot Recommendation](https://github.com/bounswe/bounswe2017group4/blob/master/Telegram%20UI%20Recommendation%20Mobile.jpg)

## End of Conversation
 
When the conversation comes to an end, Chatbot finds a book for the user.
 
![End](https://github.com/bounswe/bounswe2017group4/blob/master/Telegram%20UI%20Conversation%20End.jpeg) 
![End](https://github.com/bounswe/bounswe2017group4/blob/master/Telegram%20UI%20Conversation%20End%20Mobile.jpg)

## Sample Conversation

Chatbot tries to find a book for the user and in order to do that it asks some question for filtering books. In this process, chatbot asks questions in natural language to narrow down the set of books. Chatbot also makes use of annotations in this step.

As the conversation goes on, ChatBot picks a prominent book that fits the user's interests in terms of annotations. It gives random examples from section names: one from the beginning, one around the middle, and one towards the end.

If the user asks for more information, it collects data from the dbpedia page of the book -if there is any-, and user ratings from some popular sites.

When the conversation comes to an end, Chatbot waves the user goodbye.

**User** - Hey

**Bot**   - Hi, Mehmet. Nice to see you. Shall we find you a new book?

**User** - Yes, actually I'm looking for a book about medieval times.

**Bot**   - What interests you about medieval times?

**User** - Well, knights and crusades mostly.

**Bot**   - How about Jerusalem?

**User** - Yea, definitely Jerusalem too.

**Bot**   - I feel you would enjoy the book "Jerusalem: The Biography". It has sections like "The World of David", "The Umayyads: The Temple Restored", "Napoleon in the Holy Land".

**User** - Hmmm sounds very interesting. Can you tell me more about it?

**Bot**   - Jerusalem: The Biography is a 2011 bestselling non-fiction book by British popular historian and writer Simon Sebag Montefiore. 

Drawing on new archives, current scholarship, his own family papers and a lifetime's study, Montefiore illustrates the essence of sanctity and mysticism, identity and empire in a historical chronicle of the city of Jerusalem, that many believe will be the setting for the Apocalypse.

70% of the readers on Amazon rated it 5/5.

**User** - Alright. I'll read this one. Thanks.

**Bot**   - You're welcome, Mehmet. Do not forget to rate it and leave a comment after you are finished reading it :)
