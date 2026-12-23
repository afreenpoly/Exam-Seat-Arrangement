# Exam Seat Arrangement

[Project website](https://exam-seat-arrangement.onrender.com/)

Import student lists and timetables, select available classrooms and generate seating plans by exam date. Administrators can review the assignments and students can look up a seat using a roll number. The placement logic aims to separate students taking the same subject. Check each plan before relying on it.

## Run locally

Use Python 3.9 in an isolated environment for the older pandas pin, plus a local MongoDB server. Flask renders the HTML and Bootstrap templates. PyMongo handles records and pandas with openpyxl reads Excel workbooks.

```sh
git clone https://github.com/afreenpoly/Exam-Seat-Arrangement.git
cd Exam-Seat-Arrangement
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt "numpy<2"
```

On Windows, create the environment with `py -m venv .venv` and activate it in PowerShell with `.\.venv\Scripts\Activate.ps1`.

### Configure your working copy

In [app.py](app.py), replace the machine-specific upload path and the hosted MongoDB URI assignments with these local settings. Keep them before any code that uses them.

```python
app.config["UPLOAD_FOLDER"] = os.path.join(app.root_path, "uploads")
MONGO_URI = "mongodb://127.0.0.1:27017/"
```

The original URI uses `MONGO_PASSWORD` with a specific remote host. Use an isolated database for this exercise. The app opens `Studetails`, stores credentials directly and includes reset routes that remove data. Use fictional people and a disposable password.

Start Flask from the root so it can find `static/dates.txt` and `uploads/`.

```sh
python -m flask --app app run --host 127.0.0.1
```

## Generate a sample plan

1. Open [Admin login](http://127.0.0.1:5000/admin/login) and register a test administrator.
2. Use the formats in [Student Data](Student%20Data) and [Student Timetable](Student%20Timetable) to make small test workbooks. Preserve the column headings and sheet names.
3. Upload the relevant years, select rooms and generate the seating plan. Check the date and class lists under [View seating](http://127.0.0.1:5000/viewseating).
4. Try a test roll number on the [student page](http://127.0.0.1:5000/student). The app also writes seating files under `static/`. Keep this instance private.

## Screenshots

![Admin page](Screenshots/admin1.png)

![Student details](Screenshots/studetails.png)

[More screenshots](Screenshots)

## License

[MIT](LICENSE)
