# Random Workout Session Generator

A Python program that runs an interactive workout session. It randomly picks exercises and reps, tracks your progress, and prints a summary when you are done.

---

## What It Does

- Reads a list of exercises from a comma-separated string
- Randomly selects an exercise and a number of reps each round
- Prompts you to press Enter for a new exercise or type `done` to finish
- Tracks total reps per exercise throughout the session
- Prints a full summary of your workout when the session ends

---

## How To Run

1. Make sure you have Python 3 installed.
2. Clone this repository.

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

3. Open the notebook or run the script directly.
4. Edit the `exercises` variable and rep range to customize your session.

```python
exercises = "push-ups,squats,plank,jumping-jacks,lunges"
run_session(exercises, min_reps=5, max_reps=10)
```

5. Press Enter to get a new exercise. Type `done` to end the session.

---

## Sample Output

```
Finished loading 5 exercises.
Press Enter for an exercise, or type 'done' to quit:
Picking a random exercise
Generating a random number of reps...
Ready?
Set....
Do 8 push-ups!
Press Enter for an exercise, or type 'done' to quit: done

Session summary:
push-ups - total reps: 8
squats - total reps: 0
plank - total reps: 0
jumping-jacks - total reps: 0
lunges - total reps: 0
```

---

## Project Structure

```
workout_session/
│
├── workout_session.ipynb   # Main Jupyter notebook with all functions
└── README.md               # Project documentation
```

---

## Functions

| Function | What It Does |
|---|---|
| `load_exercise_list(csv_text)` | Splits the input string into a list of exercise names |
| `initialize_stats(names)` | Creates a list of zeros to track reps per exercise |
| `pick_random_exercise_index(values)` | Returns a random valid index from the exercise list |
| `pick_random_reps(min_reps, max_reps)` | Returns a random integer within the given rep range |
| `record_attempt(index, total_reps, reps_this_time)` | Updates the rep count for the selected exercise |
| `print_instruction(exercise_name, reps)` | Prints the dramatic countdown and exercise instruction |
| `summarize_stats(names, total_reps)` | Prints the final rep totals for each exercise |
| `run_session(exercises_csv, min_reps, max_reps)` | Runs the full interactive workout session |

---

## Requirements

- Python 3.x
- `random` module (built-in)
- `time` module (built-in)

No external libraries needed.

---

## Customization

Change the exercises and rep range to fit your workout goals.

```python
exercises = "burpees,mountain-climbers,sit-ups,pull-ups"
run_session(exercises, min_reps=10, max_reps=20)
```

---

## About

Built as part of the Universal AI course. The project demonstrates core Python concepts including functions, lists, loops, random number generation, and modular program design.

---

## Author

Waliyullahi | Data Science Fellow, 3MTT Nigeria | NYSC Corps Member
