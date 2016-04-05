# Spoilers
This page gives the background of how and why I wanted to start this project. It will have solved puzzles though so... you know...

![Spoiler Alert](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/Spoiler-ALERT_c_94101.jpg)

Shield your eyes! Retreat!

I warned you!

# In The Bunker

This is the area that originally got me interested in writing a program to solve the puzzles. You are first presented with Grids in which some of the inner Squares have a blob of color, or a "rule color". The first few are small 4x4 Grids with only a couple of squares filled in with color. Then they start getting a bit bigger:

![Bunker Color Puzzle 6 Unsolved](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/Bunker6_unsolved.jpg)


After a bit of trial and error you find out that you can draw any Path from the lower-left corner to the upper-right, as long as none of the Squares are grouped with Squares of a different color. You don't have to have *all* the Squares of a certain color in one group either, and of course that's a twist they throw out later once you think you have the logic down ;)

Stated another way: each Partition of Squares defined by the Path must have exactly 0 or 1 "rule colors". (The empty blue Squares don't count either way). 

Now, this one is not that tough. And I'm sure that you (clever reader that you are) could solve it in your mind in just a few seconds. The colors are all lined up in nice, neat columns! We could just slice this thing up vertically and be done.

![Bunker Color Puzzle 6 Solved](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/Bunker6_solved.jpg)

The Witness does a fantastic job of presenting you with a smooth grade of puzzle difficulty, and so next you're doing the same puzzle except that now the middle 4 squares are rotated 90 degrees. Now the yellow and white squares need to be split horizontally, so this one is harder to eyeball.

![Bunker 7](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/Bunker7_unsolved.jpg)

But then eventually you get to puzzles like this:

![Bunker Color Puzzle 8 Unsolved](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/Bunker8_unsolved.jpg)

I took a few dozen (or more) passes at this in-game with no success. I went on vacation the next day but couldn't get this puzzle out of my head. For me, the puzzles in this game can be roughly split into two categories:

* Puzzles I can't solve because I don't understand the underlying mechanic or "rule system".

These are the ones that I love. That feeling when it "clicks", and you understand what the symbols on the Squares mean... mmm... there's just nothing like it. The *only* thing that might be better is when you get to a puzzle where you *think* you know the rules... but they don't work. You've already solved several easier variants so you *know* that the game must be bugged. You start thinking about [emailing the developers](http://kotaku.com/the-witness-the-kotaku-review-1754919626) and letting them know the error of their ways. But then... hmmm... maybe if I try...

Oh! And then it clicks again, but even harder. You realize you only understood *part* of the rule. Now you're rushing back to the simpler, solved puzzles and marveling at how well they disguised it and led you down the primrose. Like when Einstein's equations collapse into Newton's at non-relativistic speeds. It's just beautiful.

But then of course there's the other type:

* Puzzles I can't solve even though I know exactly what the rules are, because the number of possibilities is too big for my brain.

For example, there are 79,384 possible Paths you could draw on this 6x5 Grid. Now, some Paths are obviously wrong, even to the eye. You know that any solution Path must run directly between adjacent, differently colored Squares. There are 3 places on this puzzle where different colors are directly next to each other. If you filter out all Paths that don't traverse those 3 Edges, it brings the number of options down to 4,666. Better, but still enough to get me wondering how hard it would be to throw together a brute-force solution... ;)

Now, if you know much about Graph Theory, you're probably thinking: "Ah yes, this is a simple problem. The Path slices the original Graph into sub-Graphs. Count the distinct rule colors in each sub-Graph."

But, the last time I worked with Graphs was college, and even then we spent way more time on Trees. But, I did remember hearing a presentation by [Dr. Xiaowei Xu](https://plus.google.com/108067642796291951215) on some research he was doing into graphing genes and specifically genetic disease indicators. He was truly passionate about the power of Graphs and other types of networks to describe and analyze complex problems. Plus, they were just pretty to look at, and that never hurts ;)

So, when [The Witness](http://the-witness.net/) came out, it seemed like the perfect excuse to play with tons and tons of Graphs! I've been doing mainly SQL the past few years. I love it, and I've learned a ton about databases, but sometimes you just get the itch to code in a more "traditional" language, you know? I've always loved Python, ever since reading [this comic](https://xkcd.com/353/), so I decided to install Eclipse, dust off [this excellent book](http://www.amazon.com/Programming-Python-Mark-Lutz/dp/0596009259) and give it a whack.

My initial implementation used only Nodes and Graphs, and it got the job done, but once I started adding other "rule symbols",it quickly became apparent that having an Edge class would make things much easier (or at least cleaner). Right now the Nodes are getting "dumber" and I'm putting all the action in Edges. Entities and relationships...

Of course, the very next puzzle in the Bunker was this:

![Bunker Color Puzzle 9 Unsolved](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/Bunker9_unsolved.jpg)

I'll save you some time, there's no Path that segregates the colors. But that's what I love about this game, there's always another twist.

Like many programmers, I've kicked around the idea of getting into Open Source stuff for a long time. College was mostly Microsoft based systems, but at my first job a [fellow hacker](https://plus.google.com/+ThaddBrooks) really showed me what Linux can do, and I've been hooked ever since. Of course I support the Open Source model *in theory* but actually contributing? I mean that's... intimidating. What if I find out I'm not as good a dev as I thought I was? What if there's like... this super smart guy on the team and he sees my code and says, "You're doing *what*? **Here?** Do you not even *know* about \<algorithm, data structure, tool\>?" And besides, I'm super busy with work and life and I wouldn't even get paid to... Besides, the projects I'm interested in use Git and it's supposed to be really complicated. I probably wouldn't even be *able* to contribute...

There's always something. So I decided that the step I could take would be to just put *something* out there and learn. To   see if anyone else out there is interested in solving puzzles in a silly video game. Of course, [there are](https://github.com/thefifthmatt/windmill-client) and their solution solves a bunch that mine can't and has a gorgeous GUI. But I guess that's how it goes ;)
