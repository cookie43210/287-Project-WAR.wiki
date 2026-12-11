
This module was where our FSM for the game was placed. The FSM contains all the game logic for the game It has 8 states that drive gameplay from start to finish:
1. Start: Initializes all variables to start the game 
2. Shuffle: The deck is shuffled 52 times to make gameplay differ between each game
3. Deal: The deck is split in half, with one half going to P1 and the other half going to P2
4. P1_Turn: P1 presses key one to play their top card
5. P2_TURN: P2 presses key one to play their top card
6. COMPARISON: Determines in P1 or P2 wins and increments the score. War is triggered if there is a tie
7. War: When a tie happens, each player plays three cards, and the top card breaks the tie
8. Game Over: When all cards are played or War cannot happen, the player with the high score wins.

This module instantiates an lfsr to make a random slot index that a card is placed into during Shuffle.


The hardest thing to implement in the game logic was the shuffling of the cards. Currently what the module does is it initializes the deck, and then though each clock cycle, a card is added to a random slot in the deck. Then the deck is split in half, making it so the cards that are distributed to each player are different each round. In the future we would like to make the deck shuffle more times to increase gameplay variability, but we were able to achieve fairly random gameplay with our current implementation.

Attatched is a short demo of how you can see the cards are shuffled. Pressing KEY[0] resets the game and each time a game is started the first pull shows a different combination of cards: https://youtube.com/shorts/G0GbAoSOXwA?feature=share