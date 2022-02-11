## Main Idea
The main idea for my create task my rendition of a popular internet game called 'Cookie Clicker.' The main premise of this game is that the user clicks on a cookie, and they will receive a cookie per click. The cookies they receive are treated as a form of currency to purchase upgrades that allow more cookies per click as well as forms of passive income. 

### User interaction
The user interaction in this project will be the user clicking cookies and purchasing upgrades. The game is meant to simulate a cookie shop, so the user will also be allowed to choose the name of the shop. One idea for future development will be random newsletter popups describing the popularity of the shop as the user gets further into the game.

### Procedures
The main 'complicated' part of this project will be programming the passive income feature. Based on the number of upgrades and which upgrades were purchased, a set amount of cookies need to be added to the user's income at a set rate. I will have to create numerous functions to properly execute this idea.

### List implementation idea
One way that I thought I could implement the use of a list is for telling the program which upgrades the user has purchased. A list could look something like [13, 5, 4, 2, 0] with each index of the list representing the amount of a certain type of upgrade the user has (ex: 13 of one type of upgrade, 5 of another type) which will allow me to make one function that calls to each index of the list to calculate passive income.