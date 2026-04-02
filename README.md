# Work Hours Calculator

A simple Python tool for calculating worked hours, extra breaks, and expected end-of-work time.  
The script also logs each work session into an Excel spreadsheet (`WorkLog.xlsx`) for record‑keeping.

---

## Features

- Calculates your worked time based on:
  - Start hour
  - Start minute
  - Extra break minutes (in addition to a fixed 30‑minute lunch)
- Prints:
  - Total hours and minutes worked
  - Decimal hours worked
  - Expected time you can stop working ("off time")
- Automatically writes a new entry to an Excel log file:
  - Date (automatically added)
  - Start time (hour + minute)
  - Hours worked
  - Minutes worked
  - Extra break minutes

---

## Project Structure


work_hours_calculator.py   # Main Python script
WorkLog.xlsx               # Excel file used for logging daily work
README.md                  # Project documentation



---

## How It Works

You run the script, enter your work start time, and any extra break minutes.  
The script will:

1. Calculate how many hours and minutes you have worked so far.
2. Normalize hours/minutes (e.g., 1h 75m → 2h 15m).
3. Calculate at what time you are allowed to stop working (based on 7.4 hours + a 30‑minute lunch + extra breaks).
4. Append the results to the first empty row in `WorkLog.xlsx`.

---

## Excel Log Format

Each entry written to the Excel file contains:

| Column | Description                  |
|--------|------------------------------|
| A      | Date (YYYY‑MM‑DD)            |
| B      | Start hour                   |
| C      | Start minute                 |
| D      | Hours worked                 |
| E      | Minutes worked               |
| F      | Extra break minutes          |

The script automatically finds the next empty row.

---

## Usage Instructions

### 1. Install Requirements

This project uses the `openpyxl` library:


pip install openpyxl


### 2. Run the Script


python work_hours_calculator.py


### 3. Provide the requested inputs

Example:

    Work start time hour (0–23): 9
    Work start time minutes (0–59): 15
    Extra break (in addition to 30 minutes lunch) 10

The script will then display:

*   Current time
*   Worked hours + minutes
*   Worked hours (decimal format)
*   Off-time

And write the results to the Excel log.



## Configuration

Update the Excel file path inside the script if needed:


input_file = r"C:\Users\mct\PythonScripts\work_hours\WorkLog.xlsx"




## Requirements

*   Python 3.x
*   `openpyxl` (for Excel read/write)



## Notes and Recommendations

*   This script is ideal for personal work‑time tracking.



## License

This project is licensed under the MIT License — see the LICENSE file for details.


## Author

Created by **Michael Teglgaard** for personal work‑time tracking.

