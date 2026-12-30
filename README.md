# Conway's Game of Life

A C++ implementation of Conway's Game of Life, exploring cellular automata, emergent behavior, and grid-based simulation.

![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-blue)
![Domain](https://img.shields.io/badge/Domain-Cellular_Automata-green)

## Overview

Conway's Game of Life is a zero-player simulation in which
a population of cells evolves over successive generations
according to a small set of mathematical rules.

This project implements the simulation in C++, using
two-dimensional grids, file-based initialization,
neighborhood evaluation, and console-based visualization.

The project explores how simple local rules can produce
complex global behavior.

## Features

- Two-dimensional cellular automata simulation.
- Grid size of 90 × 159 cells.
- File-based initialization of living and dead cells.
- Automatic generation of successive states.
- Multiple initial pattern configurations.
- Console-based real-time visualization.
- Multiple-world simulation.
- Time-based switching between six evolving worlds.
- Separate implementations exploring different grid
  boundary and visualization approaches.

## Rules of the Game

Each cell interacts with its eight neighboring cells.

| Rule | Condition | Result |
| --- | --- | --- |
| Underpopulation | Fewer than 2 live neighbors | Cell dies |
| Survival | 2 or 3 live neighbors | Live cell survives |
| Overpopulation | More than 3 live neighbors | Cell dies |
| Reproduction | Exactly 3 live neighbors | Dead cell becomes alive |

All cells are updated simultaneously during each generation.

## Simulation Workflow

```mermaid
flowchart TD
    A[Load Initial Pattern] --> B[Initialize Grid]
    B --> C[Display Current Generation]
    C --> D[Count Living Neighbors]
    D --> E[Apply Conway's Rules]
    E --> F[Store Next Generation]
    F --> G[Update Grid]
    G --> C
```

## Example: Blinker Pattern

The blinker is an oscillator that alternates between
two configurations.

Generation 0:

```text
. . . . .
. . O . .
. . O . .
. . O . .
. . . . .
```

Generation 1:

```text
. . . . .
. . . . .
. O O O .
. . . . .
. . . . .
```

The pattern returns to its original configuration
in the next generation.

## Repository Structure

```text
Game-of-Life/
├── BSCS23115-project-3-P1.cpp
├── BSCS23115-project-3-P2.cpp
├── BSCS23115-project-P3.cpp
├── Text.txt
├── Text12.txt
├── Text13.txt
├── Text14.txt
├── Text15.txt
├── Textc1.txt
├── Textc2.txt
├── Textc3.txt
├── Textc4.txt
├── Textc5.txt
├── Textc6.txt
└── README.md
```

## Implementation Versions

| Version | Description |
| --- | --- |
| Part 1 | Basic cellular automata simulation |
| Part 2 | Alternative boundary-handling implementation |
| Part 3 | Six evolving worlds with timed visualization switching |

## Getting Started

### Clone the repository

```bash
git clone https://github.com/hassanm849/Game-of-Life.git
cd Game-of-Life
```

### Requirements

- Windows operating system
- C++ compiler
- Visual Studio or MinGW

The existing implementation uses Windows-specific
console functionality.

Compile each source file separately because each contains
its own main function.

Example using the Visual Studio Developer Command Prompt:

```cmd
cl /EHsc BSCS23115-project-3-P1.cpp
BSCS23115-project-3-P1.exe
```

Keep the corresponding text pattern files in the
working directory.

## Concepts Demonstrated

- Programming fundamentals
- Two-dimensional arrays
- File handling
- Simulation algorithms
- Neighborhood traversal
- State transitions
- Cellular automata
- Time-based program behavior

## Computational Complexity

For a grid containing R rows and C columns,
each generation examines every cell and its neighbors.

- Time complexity per generation: O(R × C)
- Space complexity per world: O(R × C)

## Future Improvements

- Graphical visualization.
- Interactive pattern editing.
- Configurable simulation speed and grid size.
- Cross-platform compatibility.
- Improved boundary handling.
- Parallel generation computation.

## Project Status

Academic programming project exploring simulation,
algorithmic thinking, and emergent behavior.
