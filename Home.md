Welcome to the maze4c wiki!

# Guide:

## Repository [https://github.com/econrad003/maze4c](https://github.com/econrad003/maze4c)

* The *gallery* folder contains *png* demonstration images.
* The *movies* folder contains some animations saved as *mkv* movies.
* The *demos* folder contains demonstration modules written in Python 3.
* The documentation in the *doc* folder and its subfolders contains walk-throughs as well as descriptions of most of the modules.
* The *mazes* folder is a Python package.  You'll need Python 3, preferably a more recent version, although I'm trying not take advantage of recently added features.

This wiki was last updated on **November 24, 2025**.  The documentation in the *doc* folder is kept up to date.  This wiki will only get occasional updates.

# Getting Started

You'll need Python 3 (of course).  Also, for imaging the mazes, you'll need *matplotlib* and *numpy*.  I will eventually add turtle graphics, but, at the moment, turtle graphics are low on my priority list.

Start in the *doc* folder.

The simple binary tree is a good place to start.  The documentation is in the file:
* *doc/Algorithms/simple\_binary\_tree*

Also, get a copy of the Jamis Buck book or visit his blog, or better yet, both.  (See the references at the end of the *README.md* file for this project.)

# Hello World Example

Assuming you have Python 3 installed and have unpacked a copy of this repository in a folder, change your working directory to that folder.  Then:

Run the Python interpreter:
```
     > python3
```
In the Python interpreter, execute the following commands:
```
from mazes.Grids.oblong import OblongGrid
from mazes.maze import Maze
maze = Maze(OblongGrid(8, 13))   # create an empty maze
from mazes.Algorithms.wilson import Wilson
print(Wilson.on(maze))           # carve the maze
print(maze)                      # display your creation on the console
```
