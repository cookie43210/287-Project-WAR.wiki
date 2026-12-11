This module is the top-level module for our game and contains all of logic to show the game on the VGA. It instantiates War_FSM so that game logic is connected to what is shown on the display. We wanted the screen to look like a card table, so we used a green background with a deck position at the top for Player 1 and another at the bottom for Player 2. When a player presses their button, their card moves toward the middle of the screen. Both cards stay at the same horizontal position. 

A card is drawn using x and y coordinate. We use those coordinates to decide where to draw a white card that spot. We use coordinates relative to the card’s corner to draw boxes that contain the card rank and suit so the symbols move with the card.

This module instantiates debouncer.v to properly register player input. It also instantiates Seven_Segment.v displays for the scores. Player 1’s score appears on HEX1 and HEX0, and Player 2’s score appears on HEX3 and KEX2. When the game is over the displays switch from the scores to P1, P2, or ---- (to signify a tie).

The most difficult part of for drawing the cards was getting the ranks and suits to properly render on the card. It was especially hard to create the spades suit, so in the future we would spend more time to get the spades suit to look more recongizeable.

We could have also added a message at the end that said which player had won, “War!”, or the points in the screen. Currently, players must pay attention to see if their card ranks match each other, and having that screen would make the game both more visually interesting and easier to follow


//Take picture of each suit


