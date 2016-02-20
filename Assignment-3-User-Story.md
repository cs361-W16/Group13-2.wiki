[Link to UML Diagrams](UML Diagrams)

Card: As a User, I want to be able to choose which deck to play with, so that I feel the game is worth paying for. 
Conversation: 
* -The user should have the chance to choose which deck they want to play with at the beginning of the game. 
* -The US deck option should have the deck as currently exists 
* -The Spanish deck option should support a standard Spanish Deck 
   1.  The deck consists of 40 cards, divided into 4 suits: Coins, Cups, Swords and Clubs. 
   2.   Each Suit consists of 1-7, Jack, Knight, and King. The "Ace" is 1, and is low. 
* -The game logic (such as remove and move) should work for both decks. 

Confirmation: 
* When all of our TDD test pass
* We can verify differences between the decks on the model end
    1. IE: We have different decks implemented in the model for the Spanish and English choices
* There is a superclass for general Decks
* The game class controls the general Deck class
   1. Calls the correct child of the general deck
   1. Applies the correct deck, suit, and numerical value
* The game can be instantiated with either a Spanish or English version 

