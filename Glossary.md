Let's try to state this more formally by defining some terms:
* Node: ...
* Graph: ...
* Grid: A special type of Graph in which the Node positions can all be described in (x,y) coordinates. The most common type of Puzzle in the game by far.
* Square: A Node in the Inner Grid. These often have symbols on them that determine the rules of the puzzle.  
    TODO: From the perspective of the Outer Grid I think this is a called a Hole or [Chordless Cycle](http://mathworld.wolfram.com/ChordlessCycle.html)
* Partition: A sub-set of Squares bounded by the Path and the edges of the Puzzle itself.  
    Note that this can be the entire Puzzle in cases when the Path just goes around an outer edge.  
    TODO: I believe the technical term here is [Induced Subgraph](http://mathworld.wolfram.com/Vertex-InducedSubgraph.html).  
* Shape: ...