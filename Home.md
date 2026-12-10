Introduction
This project is a condensed version of the popular card game "War". War is a two player card game that uses a standard 52 card deck. The deck is shuffled and then distributed evenly to two players. In each round, both players draw their card face up. The player that plays the card with the higher rank (Ace high) wins the round. In the event that both players play a card with the same rank, War is triggered. During War, each player draws 3 cards, with their third card being drawn face up. Whoever's third card is the higher rank wins all played cards. If another tie happens, War takes place repeatedly until the tie is broken. The game is played until one player has won all the cards.

Our Version
The version of War that we implemented for our design slightly differs from the original gameplay of wars for both simplicity and time. Here is a list with how our implementation differs from the original rules
1. Duration of Gameplay: In our game, the deck of cards is only gone through once, to shorten gameplay because a standard game of war can take several minutes to fully complete.
2. Ace: In our game, Aces are low. This is because we encoded them as low and did not see the need to change that.
3. Score: To simulate cards being collected, Player 1 and Player 2 each have scores, which represent how many cards they have collected: i.e if a player wins a normal round their score goes up by two, or if they win War they get 6 points.

Design: 
 Our design was implemented two parts: The game logic and the display

Game Logic: The game logic is contained in War_FSM. The FSM contains ### states that drive gameplay from when the deck in first created and shuffled to the end of the game, where the winner is determined
Display: The top module of the game is contained in vga_driver_to_buf: It contains code for rendering the the cards, and 
Other:  A seven segment display module is used to show the score and winner on the seven segment display. A debouncer module is used to fix key inputs that drive gameplay.




## Citations: 

## 1. The lsfr was taken from drpeterjamieson.com from the ECE 287 exercises (Insert Link)
2. vga_driver_frame_to_buf was provided by Dr. Peter Jameison at Miami University and modified to display the game on the fpga.
## 2. Google Gemimi was used to help throughout the project







