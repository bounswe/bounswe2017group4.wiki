When I searched how to extract users' utterance while they are texting with chatbot, I found a project called wit-ai (Github page: https://github.com/wit-ai, main page: https://wit.ai/ ) They developed a system where wanted key words can be fetched and used based on need.
![makeRequest](https://github.com/bounswe/bounswe2017group4/blob/master/Wiki%20Page%20Images/Intent%20from%20user's%20utterances/makeRequestAndResult.png?raw=true)

Here in their default example, system can understand the sentence is about alarm_set and stores it as **intent** . As entities it extracts the time value, understands it is making the alarm on and sets **on_off** value as on.

For better understanding,you can try their demo product which is parsing your speech and firstly changes the **text** variable into your sentence then decides on a logical **intent**.You can make changes in the house interactively by speaking. https://labs.wit.ai/demo/index.html
Here is a screenshot.
![witAiDemo](https://github.com/bounswe/bounswe2017group4/blob/master/Wiki%20Page%20Images/Intent%20from%20user's%20utterances/wit_Ai.jpg)

I started a new project to see if I can add sentences similar to our chatbot project and fetch key words. Here are some examples.
![scienceBook](https://github.com/bounswe/bounswe2017group4/blob/master/Wiki%20Page%20Images/Intent%20from%20user's%20utterances/canYouFindMeAScienceBook.png?raw=true)
![fantasyBook](https://github.com/bounswe/bounswe2017group4/blob/master/Wiki%20Page%20Images/Intent%20from%20user's%20utterances/findMeAFantasyBook.png?raw=true)
![romanceBook](https://github.com/bounswe/bounswe2017group4/blob/master/Wiki%20Page%20Images/Intent%20from%20user's%20utterances/listMeRomanceBooksPlease.png?raw=true)
![scienceFictionBook](https://github.com/bounswe/bounswe2017group4/blob/master/Wiki%20Page%20Images/Intent%20from%20user's%20utterances/listMeScienceFictionBooks.png?raw=true)

I was able to add sentences in different templates and it found the genre name correctly in these examples, it even understood science fiction as key word even though it is a two word genre name

Wit.ai supports different programming languages including Python so it can be useful further in the project. 
