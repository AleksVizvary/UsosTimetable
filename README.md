# UsosTimetable

A Python script that turns an AGH USOS timetable into an Excel file for the groups you choose. I built it to compare possible schedules before my group assignments were confirmed.

## Set up

Clone this repository and open its folder. Create a virtual environment and install the dependencies:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

On Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

## Use it

1. Paste the URL of a public timetable from AGH USOS.
2. Select your group for each class type. When prompted, use `y` or `n` to include lectures, PE, and language classes.
3. Open the `.xlsx` file in `timetables/`. The script prints its path.

The script uses Beautiful Soup to read the timetable and pandas to build the workbook. It depends on the page structure used by AGH USOS and may need an update if that changes.

## Example output

The preview shows the workbook generated from the [sample timetable](examples/sample-timetable.html), using group 1 for labs and tutorials. The sample uses fictional class data.

![Example Excel timetable with three days and selected classes, dark preview](examples/timetable-preview-dark.svg)
