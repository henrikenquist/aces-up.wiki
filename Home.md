## Aim

To explore which strategy (combination and order of move rules) has the best odds of winning the _Aces Up_ solitaire.

## How is it going?

Current [Leaderboard](https://github.com/henrikenquist/aces-up/wiki/Leaderboard)

Join the [Ace Strategist Competition](https://github.com/henrikenquist/aces-up/wiki/Ace-Strategist-Competition)

## Example results

Since the number of unique decks is 52! (~8x10<sup>67</sup>), the number of games needed for each strategy to get a good estimate of the odds is also probably quite large. I haven't done the math, but neither did Stanislaw Ulam for the _Canfield Solitaire_ in 1946, who instead turned to John von Neumann and ran [simulations on the ENIAC](https://permalink.lanl.gov/object/tr?what=info:lanl-repo/lareport/LA-UR-88-9068) - and voilà! [Monte Carlo simulations](https://youtu.be/OgO1gpXSUzU?t=56) were born.  

The sample table below is created using game option 3 and running a session of batches with new decks and default flag settings.

Decks and moves (and more) for won games are stored in the database. Therefore it is possible to do a more rigid analysis of which strategies are best - not only looking at the odds. This kind of table doesn't paint the whole picture!

| Odds  | Strategy  | Decks   | Solutions |
| ----- | --------- | ------- | --------- |
| 65.3  | 800,100,4 | 500 000 | 7 656     |
| 84.4  | 800,200,2 | 500 000 | 5 927     |
| 121.0 | 4         | 500 000 | 4 131     |
| 150.6 | 0         | 500 000 | 3 320     |
| 176.4 | 1000      | 500 000 | 2 835     |
| 715.3 | 3         | 500 000 | 699       |
|       |           |         |           |

## Using *Aces Up Strategies*

The most simple form of playing a game consists of one deck and the default strategy (rule 0, highest card).

The most complex form of playing involves many decks, each of which are played using each of the auto-generated strategies, which in turn are based on your custom list of rules - repeated in sessions!

The latter is the most fun but might challenge both your CPU-fans and your patience (wait for the beep, Windows only).

You can do almost anything in between. It's up to you.

## Game Center

In a terminal, navigate to the root folder and type: `python project.py`

```
See README for more information.

1 - Play one game with default or custom strategy 
2 - Play different strategies for one deck
3 - Play a batch or a session of batches
4 - Batch information
5 - Strategy odds       

q - Quit

Select option:
```

## Play online

Test your strategies [online](https://enquist.pythonanywhere.com/). No download needed!

**WARNING** No results will be stored in the database when running online. Copy your results from the console!

## Aces Up - The card game

1.  Deal four cards in a row face up.
2.  If there are two or more cards of the same suit, discard all but  
    the highest-ranked card of that suit.  
    Aces rank high.

3.  Repeat step 2 until there are no more pairs of cards with the same suit.
4.  Whenever there are any empty spaces, you may choose the top card of  
    another pile to be put into the empty space.  
    After you do this, go to Step 2.

5.  When there are no more cards to move or remove,  
    deal out the next four cards from the stack face-up onto each pile.

6.  Repeat Step 2, using only the visible, or top, cards on each of the four piles.

7.  When the last four cards have been dealt out and any moves made, the game is over.  
    The fewer cards left in the tableau, the better.  
    To win is to have only the four aces left.

When the game ends, the number of discarded cards is your score.

The maximum score (and thus the score necessary to win) is 48, which means all cards  
have been discarded except for the four aces, thus the name of the game.

Source: https://en.wikipedia.org/wiki/Aces_Up

Already tired of this game? Try some of its [variations](http://www.solitairelaboratory.com/acesup.html)!


## More info

For more information see [README](https://github.com/henrikenquist/aces-up#readme), watch the shortish [demo video](https://youtu.be/g9ONYG44vq8) or head over to [Scratch](https://scratch.mit.edu/projects/852046666)