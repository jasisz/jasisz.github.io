---
title: "Pomny: what does a program need to remember?"
date: 2026-12-16
lang: en
status: growing
description: "What deserves to survive from the past? How that question turned into a small language."
---

This started with me wondering whether a program could say: about this thing, all I need to know is... I had some examples already, but they felt much too human and much too specific. There was a more general idea somewhere in there, I could feel it, though I couldn't quite explain what it was yet.

And then the question changed slightly. Why wouldn't this be a small language of its own? Maybe one in which you don't really have data structures, because you never describe what should be stored in the first place. You describe what may happen in this little world and what may be asked about it later. The language has to work out the rest.

That question became [Pomny](https://jasisz.github.io/pomny/). I think of it a bit as a world-building language now. A program describes the laws of a world, including what its inhabitants are allowed to do and know. Somewhere underneath, Pomny has to turn those laws into memory. The part that still surprises me is how often the memory can disappear again.

## A world without declared state

The smallest useful example I found was a coffee machine. You can put in any amount of money, and coffee is possible once there is enough:

```pomny
kind N = 1..

happen
    put N
    coffee    if money >= 5

word
    money = sum of N over put - sum of 5 over coffee

ask
    you : money
```

There is no balance variable to update. `money` is a word defined by what happened, and the same word is used both to answer a question and to decide whether `coffee` may happen. Pomny sees that it needs the balance, so that is what it keeps. It has no reason to keep every payment or a separate count of coffees. If I added that count to `ask`, it would suddenly become relevant and memory would have to change with the program.

Marriage is even smaller, and perhaps stranger at first:

```pomny
happen
    marry     if not married
    leave     if married

word
    married = marry since last leave

ask
    anyone : married
```

Here `married` means that `marry` happened after the last `leave`. That definition also decides which event is possible next. Pomny finds two situations: the beginning, where marriage may happen, and the married one, where leaving may happen. After `leave`, the program is back at the beginning. Nobody can ask how many weddings there were, and no future event depends on it, so there is nothing left from the previous one.

This was the first moment when the idea started to feel like more than unusual syntax. Usually I decide on some representation and then keep it correct while the program changes. Here I had written a few facts about time and observation, and the representation came out of them. Two different pasts become the same situation once every possible future treats them the same.

## Please don't make the programs easier

Of course, two-state marriage is a suspiciously friendly example. I wanted something that looked wrong for Pomny, and then something large enough that the easy explanation would stop working. Please don't simplify the program to fit the engine. Why should a clinical trial have a fixed number of patients just because that makes the state space finite and neat?

That pressure changed the language quite quickly. Programs can create patients and doctors while they run, each carrying only the memory that still matters to it. Larger examples also made it impossible to build every situation before the program starts. I began wondering whether Pomny could work things out while it was running, then return to a small table of situations once the remaining world became manageable. This sounded slightly mad, but otherwise the language would stay trapped inside its nicest demos.

The engine now calls that mode flight. It keeps facts which may still matter, looks ahead from the current world and lands in a finite situation table when it can. Flight may keep more information than the final table needs, and Pomny makes no promise that its memory is the smallest possible. Still, the same program can begin in a world too large to enumerate and later collapse into one small situation number. That started to feel like the language had hands and feet at last.

## An elephant never forgets

The same day the first version worked, I found [Elephant 2000](http://www-formal.stanford.edu/jmc/elephant.pdf), a language John McCarthy proposed in 1989. His programs refer directly to the past too. His example is a passenger who has a reservation if one was made and not cancelled since, which in Pomny is one line:

```pomny
word reservation = reserve since last cancel
```

And he described exactly the step I was so excited about... an interpreter that keeps the whole history, and some day a compiler that works out what to keep instead. Honestly, for a moment I was sad. Did I even come up with this? Then it started to feel like the opposite. I got there on my own, from a completely different side, and that is probably the best sign the idea is real. His paper opens with "An elephant never forgets!" Mine forgets ;)

Later I also looked at [Edelweiss](https://www.vldb.org/pvldb/vol7/p481-conway.pdf), which works out which entries of a growing log can be thrown away in real distributed programs. Pomny keeps no log at all, and it also forgets things that still exist but can no longer change any answer.

## The snake and the board

Once the page showed what Pomny keeps, the first thing I saw was that Snake remembered far too much. A snake is practically a queue, isn't it? I can see that by looking at the board, the program has a much harder time. Now Pomny cuts counters at the thresholds they are compared with, even growing ones, and a snake of length L keeps L numbers instead of 64. A small door example uses the same trick, so it isn't just for the snake.

![Before: the memory panel of a short snake keeps a number for every one of the 64 squares](/images/what-pomny-remembers/snake-before.png)

![After: a snake of length 6 keeps six ages, one for each square of its body](/images/what-pomny-remembers/snake-after.png)

Tic-tac-toe has 4,523 situations, so the live game is a single 13-bit number. When the game ends, the board is gone and only who won is left. `visible while` doesn't declare any state there, it only says when a square can be seen.

![The end of a tic-tac-toe game: the board is empty because Pomny has forgotten it](/images/what-pomny-remembers/tictactoe-end.png)

## Carrying only that

If the memory is all that survives from the past, then it should be the only thing worth carrying around. The page now saves exactly that in the browser, with a simple program stamp, and no event history at all. And for programs with a finite map, there is an experiment on a branch that works out every situation before the program even runs, so what ships is just the table, checked situation by situation against the engine.

You can find the [source and examples here](https://github.com/jasisz/pomny). It is still an experiment, and I am beginning to suspect Pomny itself should stay as the small core. The wrapper can provide the clock, draw the board and throw flowers for the snake. Pomny only needs to remember the part governed by its world.