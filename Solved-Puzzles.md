# Spoilers
Yup, this is where the solved puzzles are.

Shield your eyes! Retreat!

I warned you!

# Bunker

This is the area that originally got me interested in writing a program to solve the puzzles. You are first presented with Grids in which some of the inner Squares have a blob of color, or a "rule color". The first few are small 4x4 Grids with only a couple of squares filled in with color. 

![Bunker Color Puzzle 6 Unsolved](https://github.com/curiousbadger/pyWitnessSolver/blob/development/img/solutions/Bunker6_unsolved.jpg)

After a bit of trial and error you find out that you can draw any Path from the lower-left corner to the upper-right, as long as none of the Squares are "touching" Squares of a different color. Or stated another way: each Partition of Squares defined by the Path must have 0 or 1 "rule colors". (The empty blue Squares don't count either way). 

