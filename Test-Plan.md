# Test Cases

## 1. Search for a book

**Test Case ID:** 1

**Test Priority:** High

**Test Scenario:** To search book generic user uses the chatbot

**Description:** Tests if chatbot returns asked book(s) to generic user

**Designed by:** Ahmet Mert YAVUZ

**Design date:** 07/05/2017

**Executed by:**

**Execution date:**

**Related Requirements:** 1.1.1.1.4, 1.1.1.1.11, 1.2.1, 1.2.2, 1.2.4. 1.2.5, 1.2.6.

**Preconditions:** User is logged in to Telegram and opened chatbot.

Steps | Test Steps | Test Data | Expected Data | Actual Result | Status 
------|------------|-----------|---------------|---------------|-------
1| Search for a book | "I like fantastic books" | "Nice, I found 2895 books, would you like to narrow it down?" | | |
2| Narrowing | "Yes, suggest me a high rated one" | "Okay, _The Name of the Wind_ is a high rated book, do you want to see it | | | 
3| Confirmation | "Yes" | "Here is the info about _The Name of the Wind_:<br>The Name of the Wind is a fantasy novel by Patrick Rothfuss, the first book in a series called The Kingkiller Chronicle.<br>**Originally published:** 27 March 2007<br>**Author:** Patrick Rothfuss<br>**Series:** The Kingkiller Chronicle<br>**Followed by:** The Wise Man's Fear<br>**Genre:** Heroic fantasy<br>**Characters:** Denna, Ambrose Jakis, Devan Lochees, Kvothe, Bast" | | |

**Postconditions:** Generic user finds a book he/she is interested.