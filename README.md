Academic Progress Planner

A tool that reads UC Berkeley Academic Progress Reports (APRs) and turns them into data you can search and plan with.

The problem

An APR is the PDF Berkeley gives students to show which degree requirements they have finished and which are still open. It is long, hard to scan, and locked in a PDF, so there is no easy way to ask simple questions like "what do I still need to graduate?" or "which classes would count toward more than one requirement?" This project pulls the information out of the PDF and puts it in a database, so those questions become easy to answer.

How it works

The project is a pipeline with three steps.

Parse. parser.py reads the APR with pdfplumber and pulls out each requirement, its status, and the courses applied to it. grammar.py holds the rules the parser uses to recognize each part of the report.
Store. schema.sql defines the SQLite database. load_db.py loads the parsed report into it, and load_catalog.py loads course catalog data so requirements can be matched against available courses.
View. The viewer scripts generate a self-contained HTML page that shows the results in a browser, with no server needed.
Testing

APRs are messy, so I built a synthetic test APR that includes the hardest cases on purpose. Testing against it helped me find and fix three parser bugs:

Underline detection: the report uses underlines to mark structure, and the parser was misreading them.
Tables that span pages: requirement tables that continue onto the next page were being split apart.
Footer and notes text: page footers and notes were leaking into the parsed requirements.
Setup
bash
git clone https://github.com/vlopezss/[REPO NAME]
cd [REPO NAME]
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
Usage
bash
# [FILL IN: the exact commands you run, for example:]
python3 parser.py path/to/your_apr.pdf
python3 load_db.py
python3 load_catalog.py
# then run the viewer script and open the HTML file it creates

Your APR has personal information in it. Do not commit your own APR to the repository. Use the synthetic test APR for examples.

What's next
A FastAPI backend so the planner can run as a web app instead of a set of scripts.
Deciding which planning problem to focus on first for students, such as finding classes that count toward more than one requirement, or mapping out the fastest path to graduation.
Built with

Python, pdfplumber, SQLite, HTML
