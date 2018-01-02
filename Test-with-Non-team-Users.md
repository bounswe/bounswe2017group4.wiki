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
1| Enter start command | "/start" | "Hello there,this is ChatBot\nDo you want to chitchat with me for some details" | "Hello there,this is ChatBot\nDo you want to chitchat with me for some details" | OK |
2| Narrowing | "Yes, suggest me a high rated one" | "Okay, _The Name of the Wind_ is a high rated book, do you want to see it | | | 
3| Confirmation | "Yes" | "Here is the info about _The Name of the Wind_:<br>The Name of the Wind is a fantasy novel by Patrick Rothfuss, the first book in a series called The Kingkiller Chronicle.<br>**Originally published:** 27 March 2007<br>**Author:** Patrick Rothfuss<br>**Series:** The Kingkiller Chronicle<br>**Followed by:** The Wise Man's Fear<br>**Genre:** Heroic fantasy<br>**Characters:** Denna, Ambrose Jakis, Devan Lochees, Kvothe, Bast" | | |

**Postconditions:** General user finds a book he/she is interested.

## 2. View all general users

**Test Case ID:** 2

**Test Priority:** Moderate

**Test Scenario:** Verify that admin user can view all general user profiles

**Description:** Tests if chatbot returns asked general user profile(s) to admin user

**Designed by:** Berk EROL

**Design date:** 07/05/2017

**Executed by:**

**Execution date:**

**Related Requirements:** 1.1.2.3., 1.1.2.4., 1.1.2.5.

**Preconditions:** Admin user is logged in to the system and browses the general users.

Steps | Test Steps | Test Data | Expected Result | Actual Result | Status 
------|------------|-----------|-----------------|---------------|-------
1 | Select a general user | Click the general user chosen from the list | General profile information is shown | |
2 | Select to view all books of that general user | Click the button "View all books" under profile information | All books which are searched, viewed and read by that general user are shown | |
3 | Select to view all books searched by that general user | Click the button "View all searched books" under all books | All books searched by that general user are shown | |
4 | Select to view all books viewed by that general user | Click the button "View all viewed books" under all books | All books viewed by that general user are shown | |
5 | Select to view all books read by that general user | Click the button "View all read books" under all books | All books read by that general user are shown | |
6 | Select to view all ratings of that general user | Click the button "View all ratings" under profile information | All ratings of that general user are shown | |
7 | Select to view all comments of that general user | Click the button "View all comments" under profile information | All comments of that general user are shown | |
8 | Select to view all deleted comments of that general user | Click the button "View all deleted comments" under comments | All deleted comments of that general user are shown | |
9 | Select to view all reports of its comments | Click the button "View all reports" under comments | All reports of its comments are shown | |
10 | Select to view all flags of its comments | Click the button "View all flags" under comments | All flags of its comments are shown | |
11 | Select to view all reports of that general user | Click the button "View all reports"  under profile information | All reports of that general user are shown | |
12 | Select to view all flags of that general user | Click the button "View all flags" under profile information | All flags of that general user are shown | |
13 | Select to view all account suspensions of that general user | Click the button "View all suspensions" under profile information | All account suspensions of that general user are shown | |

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