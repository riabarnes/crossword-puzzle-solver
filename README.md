Crossword Puzzle Solver (Constraint Satisfaction)

This project implements a *Crossword Puzzle Solver* using the *Constraint Satisfaction Problem (CSP)* approach with *backtracking search*.  

The solver tries to place words horizontally and vertically into a crossword grid while respecting constraints (overlaps must match).


Features
- Solves crossword puzzles using *CSP + Backtracking*
- Places words horizontally and vertically
- Prints the solved crossword grid
- Easy to modify for custom grids and word lists


Requirements
No external libraries are needed.  
The project runs with *pure Python 3*.


Usage
Run the solver with:
python crossword_solver.py


Example

Input Grid
- - - - -
- - - - -
- - - - -
- - - - -
- - - - -

⁠Words List
["HELLO", "WORLD", "PYTHON", "AI"] 


Output
Solution found:
H E L L O
W - - - R
O - - - L
R - - - D
L - - - -


Next Steps
	•	Add dictionary files for larger word lists
	•	Support more complex crossword shapes
	•	Integrate heuristics (e.g., MRV, degree heuristic) to improve efficiency