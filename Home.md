Introduction
This project is a condensed version of the popular card game "War". War is a two player card game that uses a standard 52 card deck. The deck is shuffled and then distributed evenly to two players. In each round, both players draw their card face up. The player that plays the card with the higher rank (Ace high) wins the round. In the event that both players play a card with the same rank, War is triggered. During War, each player draws 3 cards, with their third card being drawn face up. Whoever's third card is the higher rank wins all played cards. If another tie happens, War takes place repeatedly until the tie is broken. The game is played until one player has won all the cards.

Our Version
The version of War that we implemented for our design slightly differs from the original gameplay of wars for both simplicity and time. Here is a list with how our implementation differs from the original rules
1. Duration of Gameplay: In our game, the deck of cards is only gone through once, to shorten gameplay because a standard game of war can take several minutes to fully complete.
2. Ace: In our game, Aces are low. This is because we encoded them as low and did not see the need to change that.
3. Score: To simulate cards being collected, Player 1 and Player 2 each have scores, which represent how many cards they have collected: i.e if a player wins a normal round their score goes up by two, or if they win War they get 6 points.

Design: Our design was implemented using 



Citations: 
1. The lsfr was taken from drpeterjamieson.com from the ECE 287 exercises (Insert Link)
2. Google Gemimi was used to help throughout the project







