## Our Version
The version of War that we implemented for our design slightly differs from the original gameplay of wars for both simplicity and time. Here is a list with how our implementation differs from the original rules
1. Duration of Gameplay: In our game, the deck of cards is only gone through once, to shorten gameplay because a standard game of war can take several minutes to fully complete.
2. Ace: In our game, Aces are low. This is because we encoded them as low and did not see the need to change that.
3. Score: To simulate cards being collected, Player 1 and Player 2 each have scores, which represent how many cards they have collected: i.e if a player wins a normal round their score goes up by two, or if they win War they get 6 points.


## Design
Our design was implemented with two main parts: The game logic and the display

### Game Logic
The game logic is contained in War_FSM. The FSM contains ### states that drive gameplay from when the deck in first created and shuffled to the end of the game, where the winner is determined
### Display 
The top module of the game is contained in vga_driver_to_buf: It contains code for rendering the the cards, and 
### Other
A seven segment display module is used to show the score and winner on the seven segment display. A debouncer module is used to fix key inputs that drive gameplay. Modules vga_driver, vga_frame, and vga_frame_driver were provided for us for the VGA but were not edited

