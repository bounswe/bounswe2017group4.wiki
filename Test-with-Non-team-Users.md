# Test Cases

## 1. Learn the name of the user

**Test Case ID:** 1

**Test Priority:** High

**Test Scenario:** Verify that bot can understand the name of the user

**Description:** Test that bot ask appropriate questions and answers accordingly.

**Designed by:** Ahmet Enes BAYRAKTAR

**Design date:** 02/01/2018

**Executed by:**

**Execution date:**

**Related Requirements:**

**Preconditions:** User is logged in to Telegram and opened chatbot .

Steps | Test Steps | Test Data | Expected Data | Actual Result | Status 
------|------------|-----------|---------------|---------------|-------
1| Enter start command | /start | Hello there,this is ChatBot. Do you want to chitchat with me for some details | Hello there,this is ChatBot. Do you want to chitchat with me for some details | OK |
2| Answer yes| Yes | What is your name? | What is your name? | OK | 
3| Enter your name | My name is ece | So ece is your name, nice to meet you | So ece is your name, nice to meet you | OK |

**Postconditions:** User is asked which book type s/he reads most.

## 2. Get book preferences of the user

**Test Case ID:** 2

**Test Priority:** Moderate

**Test Scenario:** Verify that user is asked which book type s/he reads most.

**Description:** Tests if bot asks to the user which book type s/he reads most

**Designed by:** Ahmet Enes BAYRAKTAR

**Design date:** 02/01/2018

**Executed by:**

**Execution date:**

**Related Requirements:**

**Preconditions:** User has talked with bot and given his/her name to the bot.(Test case 1 is completed)As a result bot asks "Which book type do you read most?"

Steps | Test Steps | Test Data | Expected Result | Actual Result | Status 
------|------------|-----------|-----------------|---------------|-------
1 | Write a book type | I like philosophy books | I have saved that you like philosophy books | I have saved that you like philosophy books | OK |

**Postconditions:** System shows that specific general user's profile and its information.

## 3. Rate a book

**Test Case ID:** 3

**Test Priority:** Moderate

**Test Scenario:** Verify that general user can rate a book

**Description:** Tests if the chatbot successfully posts the book rating

**Designed by:** Caglar Hizli

**Design date:** 08/05/2017

**Executed by:**

**Execution date:**

**Related Requirements:** 1.1.1.4

**Preconditions:** User logs into Telegram, opens chatbot and successfully queries about a book.

Steps | Test Steps | Test Data | Expected Data | Actual Result | Status 
------|------------|-----------|---------------|---------------|-------
1| Search for a book | "I'm looking for The Name of the Wind" | "Here is the info about _The Name of the Wind_:<br>The Name of the Wind is a fantasy novel by Patrick Rothfuss, the first book in a series called The Kingkiller Chronicle.<br>**Originally published:** 27 March 2007<br>**Author:** Patrick Rothfuss<br>**Series:** The Kingkiller Chronicle<br>**Followed by:** The Wise Man's Fear<br>**Genre:** Heroic fantasy<br>**Characters:** Denna, Ambrose Jakis, Devan Lochees, Kvothe, Bast" | | |
2| Initiate rating action | "Great, I'd like to rate this one." | "Sure, can you please rate between 1-5" | | | 
3| Rate the book | User clicks on the rating bar | "Thanks for your feedback." | | |

**Postconditions:** General user rates the book..

## 4. View book ratings

**Test Case ID:** 4

**Test Priority:** Moderate

**Test Scenario:** Verify that general user can view book ratings.

**Description:** Tests if the chatbot successfully gets the book rating

**Designed by:** Caglar Hizli

**Design date:** 08/05/2017

**Executed by:**

**Execution date:**

**Related Requirements:** 1.1.1.5

**Preconditions:** User logs into Telegram, opens chatbot and successfully queries about a book.

Steps | Test Steps | Test Data | Expected Data | Actual Result | Status 
------|------------|-----------|---------------|---------------|-------
1| Search for a book | "I'm looking for The Name of the Wind" | "Here is the info about _The Name of the Wind_:<br>The Name of the Wind is a fantasy novel by Patrick Rothfuss, the first book in a series called The Kingkiller Chronicle.<br>**Originally published:** 27 March 2007<br>**Author:** Patrick Rothfuss<br>**Series:** The Kingkiller Chronicle<br>**Followed by:** The Wise Man's Fear<br>**Genre:** Heroic fantasy<br>**Characters:** Denna, Ambrose Jakis, Devan Lochees, Kvothe, Bast" | | |
2| View ratings | "Great, can you show me the user ratings?" | "8 users: 9/10 ![](https://github.com/bounswe/bounswe2017group4/blob/master/Mockups/mockup%20for%20user%20comments%20and%20ratings/rating_bar_small.png)"

**Postconditions:** General user views the book rating..

## 5. Write a comment about a book

**Test Case ID:** 5

**Test Priority:** Moderate

**Test Scenario:** Verify that general user can write a comment about a book

**Description:** Tests if the chatbot successfully stores the comment about the book

**Designed by:** Tuna Kağan Yılmaz

**Design date:** 07/05/2017

**Executed by:**

**Execution date:**

**Related Requirements:** 1.1.1.6

**Preconditions:** User logs into Telegram, opens chatbot and successfully queries about a book.

Steps | Test Steps | Test Data | Expected Data | Actual Result | Status 
------|------------|-----------|---------------|---------------|-------
1| Search for a book | "I'm looking for The Name of the Wind" | "Here is the info about _The Name of the Wind_:<br>The Name of the Wind is a fantasy novel by Patrick Rothfuss, the first book in a series called The Kingkiller Chronicle.<br>**Originally published:** 27 March 2007<br>**Author:** Patrick Rothfuss<br>**Series:** The Kingkiller Chronicle<br>**Followed by:** The Wise Man's Fear<br>**Genre:** Heroic fantasy<br>**Characters:** Denna, Ambrose Jakis, Devan Lochees, Kvothe, Bast" | | |
2| Initiate comment action | "Great, I'd like to write a comment about this book." | "Sure, you can write your comment | | | 
3| Leave the comment | User writes comment via Telegram | "No ordinary fantasy full of pointless quests and overblown drama. " | | |
4| Store the comment | User's comment stored in database | "Thanks for your comment"|

**Postconditions:** General user writes a comment about a book.