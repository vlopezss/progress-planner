
# Academic Progress Planner (APR Parser)

A tool that reads UC Berkeley Academic Progress Reports (APRs) and turns them into a database and a web page you can search and plan with.

## The problem

An APR is the PDF Berkeley gives students to show which degree requirements they have finished and which are still open. It is long, hard to scan, and locked in a PDF, so there is no easy way to ask simple questions like "what do I still need to graduate?" or "which classes would count toward this requirement?" This project pulls everything out of the PDF and puts it in a SQLite database, so those questions become easy to answer and a planning website can be built on top of it.

## How it works

The project is a pipeline with four steps.

1. **Parse.** `parser.py` reads each page of the APR with pdfplumber and rebuilds the report as a tree: University, College, Major, and Minor sections, the requirements and sub-requirements inside them, the courses used for each one, and the courses that are eligible but not yet used. `grammar.py` holds the patterns the parser uses to recognize each part of the report.
2. **Store.** `schema.sql` defines the database. `load_db.py` loads the parsed report into it, and `setup_dev_db.py` runs the parser and loader on every PDF in `sample_reports/` in one step. Re-running is always safe because each report is deleted and re-inserted by student ID, so nothing is duplicated.
3. **Add the course catalog.** `load_catalog.py` loads a course export from the [UC Berkeley Undergraduate Catalog](https://undergraduate.catalog.berkeley.edu/) so requirements can show full course titles, units, and descriptions instead of just a course code. It keeps only undergraduate courses (numbers 1 to 199), merges duplicate rows, and flags the few course codes that point to more than one course instead of guessing which one is right.
4. **View.** `export_for_viewer.py` turns the database into a JSON file, and `build_viewer.py` places it inside `viewer_template.html` to create `viewer.html`. That page opens in any browser with no server and shows the four requirement categories as collapsible, color-coded tables, the eligible courses for each requirement, and a full course history tab.

The current test database holds 2 reports, 91 requirements, 174 courses used toward requirements, 212 eligible course options, and 6,718 catalog courses.

## The hardest part: finding the headings

Most requirement names in an APR have no code or special punctuation, so there is no simple text rule for telling a heading apart from body text. The key discovery was that every heading is underlined across its full width, while links in body text are underlined only under the linked words. The parser reads the underline shapes directly from the PDF and compares their width to the text, which works across majors and minors with very different requirement names.

## Testing and bugs fixed

Testing on only one real report risks a parser that only works for that one document. To avoid that without using another student's private data, I built a synthetic report generator (`synthetic_report_generator/`). It creates a fake Mechanical Engineering BS report for a fictional student, using only real course codes checked against the catalog. That report differs from the original Statistics BA and Data Science minor report in its college, major, breadth requirements, and lack of a minor. Testing against both reports surfaced and fixed these bugs:

- **Underline detection.** The synthetic PDF drew its underlines as thin filled rectangles instead of lines, so the parser had to accept both. That change briefly made table cell borders look like headings and inflated the real report from 61 requirements to 209. I fixed it by ignoring any underline that falls inside a table.
- **Long tables cut off at a page break.** The parser first checked where a table started to decide if it continued onto the next page. A 40-row table that started partway down a page was only partly captured (20 rows) until I changed the check to use where the table ends.
- **Small tables wrongly merged across pages.** Two short, unrelated tables near a page edge were almost joined into one. A table now counts as continuing only if the next page's table has at least two rows.
- **Footer and notes text leaking in.** Requirement notes sometimes had a copy of the course table glued onto the end. The parser now skips those repeated lines, so notes only hold the explanation text.

## Setup

Requires Python 3.

```bash
git clone https://github.com/vlopezss/progress-planner.git
cd progress-planner
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Usage

Put one or more APR PDFs in a `sample_reports/` folder, or build the synthetic test report first (see `synthetic_report_generator/README.md`). Then run:

```bash
python3 setup_dev_db.py --fresh          # parse every PDF in sample_reports/ into a new dev.db
python3 load_catalog.py --csv catalog_data/courses-report_2026-06-25.csv --db dev.db   # add the course catalog
python3 inspect_db.py                    # print a readable summary of every loaded report
python3 export_for_viewer.py             # dev.db -> viewer_data.json
python3 build_viewer.py                  # viewer_data.json + viewer_template.html -> viewer.html
open viewer.html                         # open the viewer in your browser (macOS)
```

To use a different database name or reports folder:

```bash
python3 setup_dev_db.py --db mytest.db --reports-dir other_folder/
```

## Privacy

An APR contains a student's name, ID, and grades, so the repository never includes real report data. The `.gitignore` excludes `sample_reports/`, every `.db` file, `viewer_data.json`, `viewer.html`, and the catalog CSV. Use the synthetic report for examples and demos.

## Known limitations

- The same course can count toward more than one requirement, which matches Berkeley's own reports, so a course may appear under several requirements.
- Adding up a requirement's course units does not always match the units Berkeley reports, because Berkeley applies its own unit caps. The parser trusts Berkeley's stated totals.
- The minimum units for full-time status in each college are entered by hand, not read from the PDF, and should be checked against Berkeley's current policy.
- About 3% of eligible course codes do not match the catalog, mostly because of cross-listed courses (for example, `COMPSCI 88` on the report versus `COMPSCI C88C` in the catalog) or courses that were renumbered or retired.
- The catalog export does not list which semesters a course is offered in a usable form, so the tool cannot yet tell whether a course is offered this term.

## What's next

- A FastAPI backend so the planner can run as a web app instead of a set of scripts.
- Deciding which planning problem to focus on first for students, such as showing the fastest path to graduation or finding classes that count toward more than one requirement.

## Files

| File | What it does |
| --- | --- |
| `parser.py` | Reads an APR PDF and builds the structured report |
| `grammar.py` | Text patterns and small helpers used by the parser |
| `schema.sql` | Database table definitions |
| `load_db.py` | Loads a parsed report into SQLite |
| `setup_dev_db.py` | One command to rebuild the database from every PDF in `sample_reports/` |
| `load_catalog.py` | Cleans and loads the course catalog CSV |
| `inspect_db.py` | Prints what is in the database without writing SQL |
| `export_for_viewer.py` | Exports the database to `viewer_data.json` |
| `viewer_template.html` | HTML, CSS, and JavaScript for the browser viewer |
| `build_viewer.py` | Builds `viewer.html` from the template and the data |
| `synthetic_report_generator/` | Builds a fake test report from real catalog courses |

## Built with

Python, pdfplumber, pandas, SQLite, HTML, CSS, JavaScript, wkhtmltopdf
