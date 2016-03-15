#Demo / Examples

Ok, first let's talk about the "big S"...
### BEGIN SPOILER WARNING

Obviously this whole project revolves around solving puzzles. As such, there is a chance that at some point you will see a solution to an actual in-game puzzle. **However**, my intention is actually to refrain from that absolutely as much as possible. 

**In this section in particular, I will never post actual puzzle solutions**, just simple made-up puzzles to show you what it can do.

My goal is that people can even check out and run this project without being forced to see solutions in **image** form, though you will probably see code descriptions of puzzle layouts and logic.

**The main danger in reading this section is that you will see the logic *behind* a puzzle discussed and dissected**. Since figuring out the logic is (more than?) half of this game, please do not read this if you have just started playing! Come back when you've put in a few hours or so, and I can almost guarantee you won't see anything that's a big spoiler.

Are you still reading? You understand I'm about to potentially spoil things???
### END SPOILER WARNING

Ok, let's start out with Shape puzzles. You see a bunch of them in that area with lot's of bridges over massive pits of paint or colored water. (Obviously I haven't beat it yet so I don't know the in-game name like Bunker or Dust Palace).

Let's pretend there's a puzzle like this, with entrance at the lower-left and exit at the upper-right:
![](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/example/3_tshapes_unsolved.png)

**I'm going to talk about how to solve this, look away if you don't already understand how to solve this!**

So the way I think about these is that each of these "T-Shape" Squares wants to "expand" and fill up Squares that correspond to the same shape as itself. So once we've drawn the Path, we want the "expanded" Shapes to form a Partition of the Squares bounded by the Path. Like so:
![](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/example/3_tshapes_solved.png)

So as you can see, not only do we see the solution Path, but we also colored the squares that each "T-Shape" filled, which is a nice visual cue.