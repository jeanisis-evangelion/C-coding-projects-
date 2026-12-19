# C++-coding-projects-
This is a repo meant for tracking daily coding projects during the holidays :) .

## Games:
- **Hangman** : word list loaded from a file, with strings, std::vector and basic I/O.
- **Wordle** : dictionary file, feedback coloring with ANSI codes, and a solver.
- **Uno** : deck handling and std::shuffle
- **Rock paper scissors tournament** : bots with different strategies stored as lambdas in a std::vector<std::function>.
- **Turn-based RPG battle simulator** : stats, skills as lambdas, status effects, and a data-driven monster list.
- **Roguelike**: Infinite dungeon generator with monster , items to collect and strategies .

## Maths:
- **Matrix class (doubles)** : operators, determinant, inverse, and solving linear systems.
- **Elevator simulator** : a state machine with a scheduling rule.
- **Prime sieve benchmark** : sieve of Eratosthenes, with constexpr compile-time primes as a stretch.
- **Mini ray tracer** : spheres and a plane, diffuse shading, and a PPM output.
- **Fraction and polynomila classes** : automatic reduction , evaluation and derivative , overloading operations…
- **Markov chain simulator** : transition matrices, stationary distribution, and PageRank on a small graph
- **Heat equation and wave equation solvers** : finite differences in 1D, then 2D, with an animated PPM sequence.

## Tools , data structures, etc…:
- **PPM image filters** : grayscale, blur, edge detection, and a rotate/flip via 2D arrays.
- **Binary search tree of ints with unique_ptr** : insert, delete, traversals, and a height check.
- **Logging library** : levels, timestamps, and output to several streams.
- **Expression calculator with variables** : tokenizer, recursive-descent parser, and an AST using unique_ptr.
- **Caesar / Vigenère / frequency-analysis cracker** : crack the ciphers you wrote.

## How to :
- **Research** : use Google , stack overflow or any other document on the topic and the libraries to be used in the project ( No AI )
- **Visualize** : write down the layout of the project and all it’s requirements ( how to explore each problem , etc…) 
- **Code** : write initial drafts , do not worry about writing awful code 
- **Test** : write test cases for your program , find problems and bugs and fix them
- **Clean up** : organize your code 

## Compiling modes for testing :
- **Debug** : while writing code
  
```
  g++ -std=c++20 -g -O0 -Wall -Wextra -Wpedantic yourfile 
```
  
- **Sanitize** : memory bugs

```
  g++ -std=c++20 -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer yourfile 
```

- **Release** : for simulations, plots or anything that is timed

```
  g++ -std=c++20 -O2 -DNDEBUG yourfile 
```

- **Strict** : cleaning up code before calling the end of a project

```
  g++ -std=c++20 -g -O0 -Wall -Wextra -Wpedantic -Werror -Wconversion -Wshadow -Wold-style-cast yourproject
```

## Which mode when :
-**While writing code**: debug.
-**Before moving on**: sanitize, then strict.
-**Anything you time or plot**: release.
-**A segfault you can't explain**: sanitize first, then debug with gdb or lldb.

( A makefile will be made to easily switch between modes ) 

