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

## Discard Pile ##

Once you have played something from your deck, either into a hand, onto the table or to the tableau, eventually it will leave "play".  All elements no longer in use are considered to be in the discard pile.  New elements are played (by default) to the top of the discard pile, which may be important because in some games you can rescue things either from the top of the discard (like cards in Rummy).  Others allow you to rescue things from anywhere in the discard pile.

Shy of rescuing a card, the most common time that the discard pile is directly interacted with is when the Draw Pile becomes empty.  When doing a *Shuffle* (q.v.) the draw pile may optionally reclaim the contents of the Discard Pile.  You may, however, reintroduce the cards from the discard pile back into the draw pile at any time by doing a *Readd*.

```
deck.DiscardPile.Readd(DeckSide.Top);
```

The 'side' of the deck is whether the discarded cards will end up at the top (first to be drawn) or bottom (last to be drawn).  It is often the case that after a Readd, you want to do a shuffle on the draw pile.  This is, however, not automatic.

## Hands ##

Most games have players, and it's assumed that each of those players will want to draw a *hand* from the deck at some point.  Let's say you were going to construct a set of standard Texas Hold'em hands for 10 players ...

```
var deck = new StandardCardDeck(new CardOptions());
var hands = deck.Draw(10, 2);
```

The sample code above generates an array of 10 hands that each have two cards in them.  While the *Deal()* method returns the hands to you, you are actually just getting a reference to hands held by the deck itself.  You can always regain a reference to these hands from the deck proper.

When done with a hand or hands, it's important to return their cards to the deck.  This is called *mucking* a hand.  You can *Muck* an individual hand or ask the deck to *Muck* all outstanding hands.  Once *mucked*, no operations will be able to be called on a hand without incurring an **ObjectDisposedException**, so it's best to check the *HasBeenMucked* property before calling any other operation.  As mucking is synonymous with the **Dispose** operation on a hand, you can call that instead to muck a hand.

```
var hand = deck.Hands[4];
hand.Muck(); // Player #5 folds ...
...
hand = deck.Hands[4]; // This is Player #6, since player 5's hand has been mucked.
hand.Dispose();
...
deck.Muck();  // End of hand, get all the cards back from the remaining 8 hands.
```

## Table ##

The *Table* refers to the common shared play-space used by all players in a game.  You can play elements onto a table from a hand so.

```
hand.Play();
```

That puts the element into "play" on the table.  Once there, you can either **Discard** a specific element to the Discard Pile or **Muck** all cards on the table at once.

## Tableau ##

Some games have a  concept of a play space that is a public draw space.  Often there's a fixed number of elements in this space and when one is consumed it's refilled from the draw pile.  The idea here is that this gives players a number of publicly visible options that can be chosen from, often in addition to electing to choose from a (face down) draw pile.

Both the size of the tableau and whether or not it's automatically refilled when an element is taken can be configured through options. 

```
var options = new DeckOptions
{
   Tableau = {
      InitialSize = 0,
      MaximumSize = 3,
      MaintainSize = true,
   }
};
var deck = new Deck<TrainTile>(options);
// Initialization goes here.
deck.Tableau.DrawUp();  // Fills the tableau

// Draw a card into a hand.
var hand = deck.Deal();
deck.Tableau.DrawInto(deck.Tableau[1], hand); // Adds the middle card of our 3-card tableau into the hand.
Assert.AreEqual(3, deck.Tableau.Count); // Automatically refilled.
deck.Tableau.Play(deck.Tableau[1]); // Moves the current middle element (which used to be the 3rd element) to the Table.
Assert.AreEqual(3, deck.Tableau.Count); // Automatically refilled.

```





