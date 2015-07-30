# HearthStone Hand Sim

App for deckbuilding and simulating opening hands

## Modes
### DeckBuilder

#### About Cards:
There are 3 types of cards: Minion, Spell, Weapon. Each type has different properties

##### Minion
* Mana Cost
* Card text
* Attack Value
* Health Value
* Card rarity
* Card image
* Card flavor

##### Spell
* Mana Cost
* Card text
* Card rarity
* Card image
* Card flavor

##### Weapon
* Mana Cost
* Card text
* Attack Value
* Durability Value
* Card rarity
* Card image
* Card flavor

#### About Decks:
* Must have 30 cards (no more, no less)
* Each deck must be of 1 class. Available classes: ![Hearthstone Classes](http://imgur.com/yeMR10s)
* Decks can contain cards from their class and neutral cards.
* Decks can only contain 2 of each card. Except for **legendary ** rarity cards which a deck can only contain 1 of each.

#### DeckBuilder Requirements
The app must allow rapid creation and editing of decks, preferably single touches for adding and removing cards from a deck.

Once a deck is complete, the app must have an option for presenting an overview of all the cards that it contains. The overview must present part of the card image (for identification purposes) and how many of that card the deck contains. The more cards visible in a single screen (not taking into account scrolling) the better for the user.

The must also be an option for presenting a view of the deck's mana curve. Example: ![Mana Curve](http://imgur.com/bgnSvUd)