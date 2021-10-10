## Aquiring the Executable
See the [compiling page](Compiling) for how to get the executable.

## Running the Program
The executable can be run anywhere by doubling clicking it in a file explorer or by running it with no arguments on the commandline. This is the simplest way to run the program.\
The only limitation is that the `assets` folder must be in the same directory as the executable.\
More complex usage is listed below.

## Usage
The full usage is as follows:
```
Usage: ./maze.exe [-h] (rows cols | [rows cols] -r) [-s <r> <c>] [-e <r> <c>] [-k <r> <c> [-k ...]]
        rows : the number of rows in the maze
        cols : the number of columns in the maze
        -r : generate a random maze (for this, rows and cols are optional)
        -h : display this information
        -s : the starting position, e.g., '-s <row> <column>'; default = (0, 0)
        -e : position of the exit; default = (rows - 1, cols - 1)
        -k : position for a key to be placed, may be given multiple times
        No arguments is equivalent to "-r".
```
Note: the actual size of the maze will be approximately twice as large as the given rows and columns (the program inflates the size of the maze to accomodate walls in between tiles).
