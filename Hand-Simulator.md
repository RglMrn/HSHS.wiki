#Hand Simulator
This mode simulates the draw stages of every HearthStone game which consists of the initial draw phase, mulligan phase and beginning of turn draw. The purpose of this simulator is to allow the user to evaluate the different combinations of card draws that the deck can present.

## About Draw Phases:
The draw phases vary depending on whether you are the player with the **play** (you get to play first) or if you are the player with the **coin** (you play second).

### Initial Draw Phase
The initial draw phase occurs as soon as the game begins. You draw x amount of cards depending on whether you have the **play** or the **coint**. After you draw the cards you advance to the **mulligan phase**.  
**Play**: Your initial draw phase consists of **3** card draws  
**Coin**: Your initial draw phase consists of **4** card draws

### Mulligan Phase
The mulligan phase occurs right after the **initial draw phase**. During this phase you are allowed 60 seconds to change **any or all** of your cards, this act is called a **mulligan**. The cards that will be changed must all be selected at the same time. 

When you decide to mulligan the selected cards will go back to your deck and you will draw cards to replace each card changed. You **cannot** draw a card that you decided to mulligan. If you have 2 copies of a card, you can still draw the other copy when you mulligan a card.
**Play**: You can mulligan **any or all** of your 3 cards
**Coin**: You can mulligan **any or all** of your 4 cards

**Example**  
I'm the player with the **play** and my initial draw phase consists of:  
[Starting hand](http://imgur.com/e4ftNpY) Holy Nova - Power Word: Shield - Northshire Cleric

I replace Holy Nova and Power Word: Shield:  
[Mulligan](http://imgur.com/qbqlsn2) ~~Holy Nova~~ - ~~Power Word: Shield~~ - Northshire Cleric

I draw 2 cards and get:  
[After Mulligan](http://imgur.com/6cfzOXV) Silence - Cabal Shadow Priest - Northshire Cleric

### Beginning of Turn Draw
At the beginning of each turn the player draws 1 card from their deck. The only difference between the **play** and the **coin** happens during the first turn of each player.  
**Play**: You draw 1 more card. Making a hand total of **4** cards  
**Coin**: You get a **[coin](http://hydra-media.cursecdn.com/hearthstone.gamepedia.com/c/c9/The_Coin%28141%29.png)** and then draw 1 more card. Making a hand total of **6** cards

## Hand Simulator Requirements
The app should store a history of past simulations for any given deck. We still have to evaluate how long can the history be and how to track what simulations belong to each iteration of a deck (assuming it undergoes changes).