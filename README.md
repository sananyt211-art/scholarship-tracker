Scholarship Tracker

A lightweight, no-dependency Python tool to track master's scholarships (fully and partially funded, in Pakistan and abroad) and always see the nearest deadline first.

Built by a civil engineering student from Pakistan who needed one organised place for HEC and international scholarships.

Features
Scholarship list stored in a simple CSV (data/scholarships.csv), easy to edit in Excel or Google Sheets
Sorted by nearest deadline; unannounced deadlines next, expired ones last
Filter by country, funding type, status or keyword
upcoming command for deadlines in the next N days
Application status: Watching, Preparing, Applied, Shortlisted, Awarded, Rejected, Closed
Export to a clean HTML page or Markdown table
Link checker for official websites
Tests and GitHub Actions CI included
Install
bash
git clone https://github.com/sananyt211-art/scholarship-tracker.git
cd scholarship-tracker
pip install -e .

Python 3.8+ is required. No extra packages.

Usage
bash
scholarship-tracker list
scholarship-tracker list --country Germany
scholarship-tracker list --funding "Fully funded" --status Preparing
scholarship-tracker upcoming --days 45

scholarship-tracker add "Example Scholarship" --country Japan --funding "Fully funded" \
  --deadline 2027-05-31 --link https://example.org

scholarship-tracker update "Chevening" --deadline 2027-11-05 --status Preparing
scholarship-tracker export --format html --output docs/index.html
scholarship-tracker check-links
Data columns
Column	Meaning
name	Scholarship name
country	Study destination
level	Master's / PhD
funding	Fully / Partially funded
eligibility	Short summary from the official page
deadline	YYYY-MM-DD, empty if not announced
official_link	Official website only
status	Your application status
last_verified	Date you last checked the official site
notes	Anything useful
Important

The included rows are starting entries only. Deadlines and eligibility change every year, so the deadline fields are intentionally empty. Open each official_link, confirm the current call, then fill in deadline, eligibility and last_verified.

Project structure
scholarship-tracker/
├── data/scholarships.csv
├── src/scholarship_tracker/   # core, cli, export
├── tests/
├── docs/                      # generated HTML page (GitHub Pages)
├── .github/workflows/         # CI + auto-publish
└── pyproject.toml
GitHub Pages (optional)

Settings -> Pages -> Deploy from branch -> main / docs. The workflow regenerates docs/index.html whenever the CSV changes.

Roadmap
Email/WhatsApp reminders before deadlines
Document checklist per scholarship (SOP, LORs, transcripts, IELTS)
Calendar (.ics) export
License

MIT
