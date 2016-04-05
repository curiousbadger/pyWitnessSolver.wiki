# Intro
Ok, first let's talk about the "big S"...
### SPOILER WARNING

Obviously this whole project revolves around solving puzzles. As such, there is a chance that at some point you will see a solution to an actual in-game puzzle. However, my intention is actually to refrain from that absolutely as much as possible. 

In this section in particular, I will only post solutions to very simple "Tutorial Bank" puzzles directly, otherwise I will make it a clickable link.

**The main danger in reading this section is that you will see the logic *behind* a puzzle discussed and dissected**. Since figuring out the logic is (more than?) half of this game, please do not read this if you have just started playing! Come back when you've put in a few hours or so, and I can almost guarantee you won't see anything that's a big spoiler.

Are you still reading? You understand I'm about to potentially spoil things???

Every puzzle in this game (that I have seen) involves drawing Paths through Puzzles that are laid out on flat Panels. The first few are simple mazes. Here is one of the first Panels in the game:

![Simple Maze Unsolved](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/example/simple_maze_unsolved.jpg)

[Click here to see the solution.](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/example/simple_maze_solved.jpg)
The Entrance Nodes are circular and slightly wider than the Paths, the Exit Nodes are rounded half-circles at the end of Paths. 

There are usually only 1 Entrance and Exit Node per Panel, but there are puzzles with (for example) 2 Entrances and 5 Exits. For example, here is another early puzzle that has two Entrance Nodes and one Exit:
![Multi Entrance Exit Unsolved](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/example/multi_ent_exit_unsolved.jpg)
[Click here for solution.](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/example/multi_ent_exit_solved.jpg)

The grey hexagons are examples of what I call Rule Symbols. These in particular mean: "you must draw draw the Path through me". In this case, only one Entrance Node will actually allow you to reach the Exit and cover all the hexagons. You can try drawing a path that doesn't cover them, but you won't actually be able to submit the solution. The uncovered hexagons "blink red"; you hear a low, brash noise universally understood to mean "Nope!", and the Path will disappear.

This "blinking red" mechanic is fundamental to the game. At no point are *any* of the Rule Symbols explained to the user via text or voice-over, so starting out you learn by trial and error. Rule mechanics are generally introduced via progressively harder iterations in a "Tutorial Bank".
![Tutorial Bank Example](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/example/tutorial_bank.jpg)

Once you get to more difficult puzzles, they may *not* show you the symbol rules you have violated by blinking red. This is important, because often you come across puzzles with symbols you have never seen. If you fail but don't see anything blinking, there is probably a Tutorial Bank you haven't found yet. The game world is set on a large island, so early in the game you are constantly coming across new symbols. The feeling of learning a new mechanic and realizing you can now solve something clear across the island is incredibly fun :)

Let's look at some of the other common Rule Symbols.
 

# Color Puzzles

These puzzles have blobs of paint on some of the the interior Squares. The objective is to draw a Path such that all distinct colors are segregated. Here is the in-game puzzle and my rendering for comparison:

![Bunker 2](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/Bunker2_unsolved_combined.jpg)  
[Click here for solution.](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/Bunker2_solved_combined.jpg)

The only difference worth calling out is that right now I'm putting colored dots on the Entrance and Exit Nodes.

Not too difficult, right? Here's the first one that might take a little thought:

![Bunker 6](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/Bunker6_unsolved_combined.jpg)  
[Click here for solution.](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/Bunker6_solved_combined.jpg)

Not too bad once you split them up vertically. I remember thinking "Hmm, rotating the middle 4 Squares by 90 degrees would make that interesting..." And of course, here's the very next puzzle:

![Bunker 7](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/Bunker7_unsolved_combined.jpg)  
[Click here for solution.](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/Bunker7_solved_combined.jpg)

Here's the puzzle that made me decide to write this program, which you can read more about in the [[Background section|Background]].

![Bunker 8](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/Bunker8_unsolved_combined.jpg "If you can eyeball this, you may be too smart for this project...")
[Click here for solution.](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/Bunker8_solved_combined.jpg)

# Shape Puzzles

Colors are pretty straightforward, Shapes were a lot trickier for me to get my head around once I got past the Tutorial Bank puzzles. Here's an example:

![Simple Shape Example](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/Shape3_unsolved_combined.jpg)  
[Click here for solution.](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/Shape3_solved_combined.jpg)

So this is fairly straightforward, draw that 3-Block "L" Shape in the Puzzle itself. Let's look at a made-up example with a few more shapes.

![](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/example/3_tshapes_unsolved.png)

So the way I think about these is that each of these "T-Shape" Squares wants to "expand" and fill up Squares that correspond to the same shape as itself. 


So once we've drawn the Path, we want the "projected" Shapes to form a Partition of the Squares bounded by the Path. Like so:

![](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/example/3_tshapes_solved.png)

Now, this is a very straightforward example. Each Shape was able to expand into other Squares, and one of the Squares it expanded into was the one that contained it's symbol. (Clear as mud?) So for instance, the "T-Shape" in the lower-left Square (0,0) was projected onto:
(0,0) (0,1) (0,2) (1,1)

So as you can see, not only do we see the solution Path, but we also overlayed each T-Shape in it's "projected" form, which is a nice visual cue.  
*EDIT*: I just realized that this is a bit confusing since the lower right Partition looks like it has a thin "ghost" T-Shape inside it. This actually is indicating that those 3 Squares were never inspected, so they are still "linked" by their Edges. The algorithm I use to build the Partitions cuts those Edges to avoid duplication of effort, but it has the nice side-effect of showing you that the program didn't waste time in a Partition with no Rule Squares. I need to include an example that's not symmetrical to make this more clear...



However, that's not always the case.

### Moveable Shapes

So now let's just swap two of the shapes.
![](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/example/3_tshapes_moveable_unsolved.png)

Now, there's no way for the T-Shape at Square (0,0) to be projected **onto** (0,0) and still be on the Puzzle. This doesn't have anything to do with potential Path solutions, you literally cannot put that Shape completely on the Puzzle and have it touch (0,0).

The answer is that the "projection" of the Shape itself can move around within the Partition, but the relative arrangement of the projected Shape must be maintained. IOW, you can't "break" the T-Shape and rearrange it into (say) a 4-Square line, no matter how badly you will want to ;)

Let's look at the solution here:
![](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/example/3_tshapes_moveable_solved.png)

Notice that this looks exactly like the first solution, and that's because it is :) The only difference is how the T-Shapes were arranged within the Puzzle.

### Rotatable Shapes

Here's where the *real* fun begins ;)

![](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/example/rotatable_shapes_unsolved.png)

This is where the coloring really comes in handy. I love being able to see not only where each shape was placed, but how it was rotated as well.

![](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/example/rotatable_shapes_solved0.png)

So now we see that the rotatable T-Shape was rotated till it's "nub" was facing left. The regular T-Shape with it's nub facing down at (1,1) got shifted up to the top of the puzzle, and the horizontal "2-Bar" was moved all the way down to the lower-left corner.

Interestingly, there's another solution for this puzzle, that illustrates how a Rotatable Shape can take any orientation:
![](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/example/rotatable_shapes_solved1.png)

In this case the regular T-Shape is still at the top, but the other was rotated till it's nub was facing right, and the 2-Bar got shifted to the lower-right corner. Note how the paths are different between the two solutions. This also occurs in the actual game, many Puzzles have more than 1 solution.

# Advanced Puzzles

Here are some examples of more complicated puzzles that combine different rules.

A treehouse puzzle combining Rule "Suns" (which are somewhat similar to Colors) and Shapes (regular and rotatable). Note that the Entrance and Exit "Nodes" are actually Edges here, which I hacked for now.
 
![Treehouse Unsolved](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/TrehouseUnkown0_unsolved_combined.jpg)  
[Click here for solution.](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/TrehouseUnkown0_solved_combined.jpg)

Here's a late-game puzzle combining Colors and Shapes.  
![Mountain Cabinet 0](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/MountainCabinet0_6x6RectGridGraph.png)  
[Click here for solution.](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/MountainCabinet0_6x6RectGridGraph0.png)

Here's a **bugger** of a puzzle that is actually 7 separate puzzles that all have to be solved at once. I was able to hack it by finding a sort-of "greatest common factor" across the puzzles.

![Mountain Multi Puzzle](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/MountainMultiPuzzle_6x6RectGridGraph.png)  
[Click here for solution.](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/MountainMultiPuzzle_6x6RectGridGraph0.png)

