# Compilation Instructions
## Targets
The project is targeted at Linux Mint and Windows 10.

## Compiling on Linux
To make on Linux, clone the repository, open a terminal in the main folder, and run make.\
The executable will be called "maze.exe", e.g.:
```
>>cd MazeGame
>>make
...
>>./maze.exe
```

## Compiling on Windows
Visual Studios 2019 was used to build the project on Windows.\
To make from Visual Studios, clone the repository and goto File -> New -> Project From Existing Code.
Select the main repository directory (the one containing the Makefile) as the Project file location and name the project. Important: make sure to add "inc" to the /I option (include search paths).

## General Instructions
The project requires the GL and png libraries; dependency details can be found in the makefile.\
It also uses std++fs (std::experimental::filesystem), so make sure to use C++14 as your standard.