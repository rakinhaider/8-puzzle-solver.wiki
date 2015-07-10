Welcome to the 8-puzzle-solver wiki!
# CSE 402: Offline Assignment 3
## Solve 8 Puzzle
Write a program to solve the 8-puzzle problem (and its natural generalizations) using the A*
search algorithm.

**The problem. **The 8-puzzle is a puzzle invented and popularized by Noyes Palmer Chapman in
the 1870s. It is played on a 3-by-3 grid with 8 square blocks labeled 1 through 8 and a blank
square. Our goal is to rearrange the blocks so that they are in order, using as few moves as
possible. You are permitted to slide blocks horizontally or vertically into the blank square. 

**Best-first search.** Now, we describe a solution to the problem that illustrates a general artificial
intelligence methodology known as the **A* search** algorithm. We define a search node of the
game to be a board, the number of moves made to reach the board, and the previous search node.
First, insert the initial search node (the initial board, 0 moves, and a null previous search node)
into a priority queue. Then, delete from the priority queue the search node with the minimum
priority, and insert onto the priority queue all neighboring search nodes (those that can be
reached in one move from the dequeued search node). Repeat this procedure until the search
node dequeued corresponds to a goal board. The success of this approach hinges on the choice of
priority function for a search node. We consider two priority functions:

1. Hamming priority function. The number of blocks in the wrong position, plus the number
of moves made so far to get to the search node. Intutively, a search node with a small
number of blocks in the wrong position is close to the goal, and we prefer a search node
that have been reached using a small number of moves.

2. Manhattan priority function. The sum of the Manhattan distances (sum of the vertical and
horizontal distance) from the blocks to their goal positions, plus the number of moves
made so far to get to the search node.

We make a key oberservation: To solve the puzzle from a given search node on the priority
queue, the total number of moves we need to make (including those already made) is at least its
priority, using either the Hamming or Manhattan priority function. (For Hamming priority, this is
true because each block that is out of place must move at least once to reach its goal position. For
Manhattan priority, this is true because each block must move its Manhattan distance from its
goal position. Note that we do not count the blank square when computing the Hamming or
Manhattan priorities.) Consequently, when the goal board is dequeued, we have discovered not
only a sequence of moves from the initial board to the goal board, but one that makes the fewest
number of moves. (Challenge for the mathematically inclined: prove this fact.)

The total description of the assignment can be found [here](https://github.com/rakinhaider/8-puzzle-solver/blob/master/CSE%20402-offline%20B2.pdf).