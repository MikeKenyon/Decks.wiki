Welcome to the Decks wiki!
------------------------------------------------

Almost every board and card game have components that are stored in treated as a logical deck. A deck is broken down into several different logical components that make up an ecosystem.  

## Deck ##

Typically, you make a Deck that is based off of some class type that represents your playing piece in your system.

```
var deck = new Deck<GameTile>();
```

## Draw Pile ##

When you think of a deck, this is almost always what you think of.  The draw pile is an ordered collection of elements.  The most common operation off of a draw pile is to shuffle it.  You can limit the number of times your deck can be shuffled.  This is common in several forms of solitaire games.
```
deck.DrawPile.Shuffle(true);
```