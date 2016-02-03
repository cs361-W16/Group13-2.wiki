For reference: https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent

As a player I want to be able to hit keys to interact with each column of the game

Dev: As a developer want to program the keys 1-4 to interact with the piles (so I can pipe the commands to the model if time allows)

Keys 1, 2, 3, 4 should correspond to each column of the game field respectively Selecting a card should highlight or give some indication of selection Hitting the same key again should unselect the selected card/column

Workflow:

Hit a key (1-4) Hit another key The correct logic should occur between the two column/cards selected Testcases:

-Tap a key --Verify that the correct column and card are highlighted -Tap a key twice --Verify that the card/column is highlighted and then un-highlighted