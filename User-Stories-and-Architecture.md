### Summary:
This project fulfills the customer request of designing 

### Target User:
The target user for this function is the average twitter user. The main focus of this program is to give the user a summary of a twitter feed at any given time so they can see how their day, or another person's day is going.

### User stories:
* As a user I want, a summary of (a) my feed, (b) someone else's feed, (c) a hashtag feed.
* As a user I want my tweets summarized in audio.
* As a business/product owner, I want to know how well my business/product is received.
* As a user, I want to know how popular my tweets are.
* As a user, I want to read the top five tweets of (a) my feed, (b) someone else's feed, (c) a hashtag feed.

## MVP
The user stories defined as the MVP are the following:
* As a user I want, a summary of (a) my feed, (b) someone else's feed, (c) a hashtag feed.
* As a user, I want to read the top five tweets of (a) my feed, (b) someone else's feed, (c) a hashtag feed.

### Architecture:
Input --> Twitter Module --> Google NLP Module --> Output

## System Design Details:
The user runs the program and a menu pops up asking the user to choose which option they want to run. Option 1 is receiving the Top 5 Tweets of their search term, and option 2 returns the sentiment of the search term.