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

I found related work only after Pomny was already running. [Edelweiss](https://www.vldb.org/pvldb/vol7/p481-conway.pdf) also derives storage reclamation from program semantics. It can discard state once that state can no longer change a result. Pomny also forgets things which still exist in the described world once they can no longer affect any answer or allowed event. A finished tic-tac-toe board is the clearest example. The winner remains observable; the squares cease to matter.

## Looking at what it remembers

For a while the page only printed a small summary of memory, which was enough until I began asking what those summaries actually meant. I wanted to see the numbers and the things Pomny kept. Once the memory panel existed, the first thing I noticed was that Snake remembered far too much. A snake is practically a queue, isn't it? If its length is L, why keep an age for every one of the 64 squares instead of keeping the L squares which still form its body?

I could see that by looking at the game, while deriving it from the program was harder. The useful generalisation turned out to be about counters and thresholds. Pomny cuts an eligible counter at the threshold it is compared with, including some thresholds which grow. In Snake it now keeps one age for each body square, so length L keeps L ages. The length and the flower still need their own memory. I then asked whether this was secretly an optimisation only for Snake. A small door program now uses the same mechanism to remember who visited lately, where the meaning of "lately" grows whenever somebody stays.

The panel made another odd fact visible. Tic-tac-toe has 4,523 situations, so choosing the current one takes 13 bits. Of course the shared tables and runtime need more memory, but the live game itself can be identified by that number. And when the game ends, Pomny forgets the board. I pushed back quite hard on the idea that `visible while` somehow declared state here. It only says when the squares may be seen. Once no move can happen, the remaining questions distinguish a win for either player from a draw, and the board vanishes from memory.

Saying "the board is forgotten" beside "one of 4,523 situations" was confusing, including to me. The page now explains which terminal situations are still being told apart and which answers distinguish them. It also shows the actual numeric fields and retained facts. This feels much more honest than a cheerful sentence claiming that Pomny forgot everything, especially in the cases where it deliberately keeps more than it has to.

## Carrying only that

If the memory is all that survives from the past, then it should be the only thing worth carrying around. The page now saves exactly that in the browser, with a simple program stamp, and no event history at all. And for programs with a finite map, there is an experiment on a branch that works out every situation before the program even runs, so what ships is just the table, checked situation by situation against the engine.

You can find the [source and examples here](https://github.com/jasisz/pomny). It is still an experiment, and I am beginning to suspect Pomny itself should stay as the small core. The wrapper can provide the clock, draw the board and throw flowers for the snake. Pomny only needs to remember the part governed by its world.