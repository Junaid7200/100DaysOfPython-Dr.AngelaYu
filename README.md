# 100 Days of Python, Built Out in Code

This repository is a working record of my progress through Dr. Angela Yu's **100 Days of Python** course. It is not a single application. It is a large, mixed workspace of beginner exercises, intermediate games, GUI projects, API automations, and a newer React-based visualization project related to traffic sign recognition research.

The codebase currently centers around three folders:

- `BEGINNER` for early Python fundamentals and console projects
- `INTERMEDIATE` for OOP, Turtle graphics, Tkinter apps, file handling, and pandas work
- `INTERMEDIATE+` for API-driven automation, email tooling, small research assets, and the `tsr-timeline` React app

Across those three folders, there are roughly **150+ tracked project files/assets** in the current repository layout.

## Repository Map

### `BEGINNER`
Early course work focused on Python syntax, control flow, functions, lists, dictionaries, and small games.

Examples:

- `Day1.py` to `Day14.py`
- Hangman helpers in `hangman_art.py` and `hangman_words.py`
- Reeborg maze/hurdle exercises in `BEGINNER/Reeborg`

This section reads like a day-by-day learning log from printing and variables up through the Higher/Lower project.

### `INTERMEDIATE`
This folder shifts into larger Python programs and project composition.

Examples:

- Snake game
- Pong
- Turtle Crossing
- Mail merge
- CSV and pandas exercises
- NATO alphabet converter
- Pomodoro timer
- Password manager
- Flash card capstone

Representative files:

- `Day23.py` for Turtle Crossing
- `Day25.py` for CSV/pandas analysis
- `Day28.py` for the Pomodoro timer
- `Day31.py` for the flash card app

This part of the repo is where the course work starts feeling like real applications instead of isolated exercises.

### `INTERMEDIATE+`
This folder contains the more API-heavy and automation-oriented material, along with later experiments.

Examples:

- `Day32.py` automated email practice
- `Day33.py` ISS overhead notifier
- `Day34/` GUI quiz app split into modules
- `Day35.py` rain alert
- `Day36.py` stock/news alert
- `Day37.py` habit tracking with Pixela
- `Day38.py` workout tracking with Nutritionix and Sheety
- `Day39/flight-deals-starter/` capstone files for the flight deal finder

It also includes:

- birthday letter templates and CSV data
- motivational quote email tooling
- research charts/CSVs/images
- `interactive_dataset_distribution.html`
- `tsr-timeline`, a standalone React app

## Highlight Projects

If you do not want to browse the repository in strict day order, these are the strongest entry points:

- `INTERMEDIATE/Day23.py`: Turtle Crossing capstone
- `INTERMEDIATE/Day28.py`: Tkinter Pomodoro timer
- `INTERMEDIATE/Day29.py`: password manager with JSON
- `INTERMEDIATE/Day31.py`: flash card capstone with persistent progress
- `INTERMEDIATE+/Day34/`: modular GUI quiz application
- `INTERMEDIATE+/Day38.py`: exercise logging with Nutritionix + Sheety
- `INTERMEDIATE+/Day39/flight-deals-starter/`: multi-file flight deals capstone
- `INTERMEDIATE+/tsr-timeline/`: React visualization for TSR history

## TSR Visualization Work

One newer thread in this repo is a small set of traffic sign recognition materials and visualizations inside `INTERMEDIATE+`.

Relevant files include:

- `tsr_timeline.png`
- `tsr_accuracy_comparison.png`
- `methods_accuracy_comparison.png`
- `methods_comparison_table.png`
- `literature_review_structure.png`
- `cnn_architecture.png`
- `interactive_dataset_distribution.html`
- `tsr-timeline/`

The React app at `INTERMEDIATE+/tsr-timeline` is a Create React App project that renders a simple TSR development timeline using `lucide-react`.

## Running the Code

### Python projects

Most Python files are standalone scripts. Run them from the repository root or from the folder that contains their supporting assets.

Example:

```bash
python INTERMEDIATE/Day31.py
python INTERMEDIATE+/Day38.py
```

Some projects depend on:

- `tkinter`
- `pandas`
- `requests`
- local image/data files
- environment variables for API keys and credentials

Several later automation projects will not run without your own secrets configured.

Examples:

- `INTERMEDIATE+/Day38.py` expects Nutritionix and Sheety environment variables
- email scripts require SMTP credentials
- some scripts assume local CSV/template/image files exist relative to the script

### React app

The TSR timeline app lives in `INTERMEDIATE+/tsr-timeline`.

```bash
cd "INTERMEDIATE+/tsr-timeline"
npm start
```

Useful scripts:

```bash
npm start
npm test
npm run build
```

Note: the current repository state includes a committed `node_modules` directory inside that app, even though `.gitignore` now excludes it.

## Repo Characteristics

This is a study repository, so it has a few properties worth knowing up front:

- file naming follows the course day structure more than production naming conventions
- many scripts are intentionally self-contained rather than packaged
- some later files are placeholders that point you to a subfolder, such as `INTERMEDIATE+/Day39.py`
- some automation helpers are machine-specific, such as `INTERMEDIATE+/run_motivation.bat`, which currently uses an absolute Windows path
- the git worktree may contain in-progress edits beyond what appears in the main commit history

## Suggested Reading Order

If you want to explore the repo efficiently:

1. Start in `BEGINNER` for the progression of fundamentals.
2. Jump to `INTERMEDIATE` for the more complete games and GUI projects.
3. Finish with `INTERMEDIATE+` for APIs, automation, and the TSR visualization work.
4. Open `INTERMEDIATE+/tsr-timeline` separately if you only care about the React project.

## Why This Repo Exists

The value of this repository is not that it presents one polished product. Its value is that it shows the transition from:

- basic Python syntax
- to object-oriented project structure
- to GUI applications
- to API integrations and automation
- to small research/visualization experiments beyond the original course path

If you are reviewing this repository, the best way to read it is as a progression of skills rather than as a single deployable system.
