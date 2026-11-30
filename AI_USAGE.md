# AI Usage Disclosure (CS 514 Final Project)

This follows the course AI policy: say where AI was used, how the team modified
or extended it, and be ready to explain and defend every part.

## Summary

We used Claude (Anthropic) on this project. Mehar Buttar directed that work.
Claude wrote first drafts of the code, the technical document, and the
presentation, working from Mehar's requirements and feedback. Mehar used those
drafts as a first base, changed and extended the code as needed, tested it, wrote
the final presentation and scripts, and has reviewed all of the code and can
explain how it works. In short: Claude (through Claude Code) drafted most of
the code, and Mehar wrote the requirements, made the design and data
decisions, then reviewed, tested and revised it.

Mehar also changed parts of the code directly and, while testing the site,
spotted things that needed to change: wrong or missing class data, pages that
didn't behave the way a student would expect, and numbers that didn't add up.
Mehar wrote those up as fixes for Claude to make, checked each fix on the
site, and sent back what was still wrong.

The live section data comes from the registrar's official Spring 2027 schedule
export, converted by code Claude drafted (`data/convert_sdsu_schedule.py`). The
team workbook in `data/template/` is no longer the source of the sections; it
still holds the GE tabs and the major coverage work.

## Where AI (Claude) was used

| Part | What Claude did | What Mehar did |
| --- | --- | --- |
| backend/sql/schema.sql | Drafted the class database schema, now 12 tables (classes, meetings, instructors, GE, majors); the analytics and feedback database files add 3 more (events, reviews, support_messages) | Gave the requirements, chose the design, reviewed and adjusted it |
| backend/models/conflicts.py | Drafted the day-pattern parsing and time-overlap logic | Reviewed, tested, and adjusted it |
| backend/models/db.py | Drafted the SQLite connection and CSV loader | Reviewed and adjusted it |
| backend/routes/*.py, backend/app.py | Drafted the Flask search, GE, and conflict-check routes | Reviewed, tested, and adjusted them |
| data/import_real_data.py | Drafted the Excel-to-CSV importer, later extended with class numbers and `--retire-existing` (tests/test_import.py) | Reviewed and used it to load the real data |
| data/convert_sdsu_schedule.py | Drafted the converter from the registrar's export to the importer's format, its report, and tests/test_schedule_convert.py with its sample fixture | Supplied the export, made the data decisions (half units, letter sections, topic titles, units of courses made of parts), reviewed the report |
| backend/search.py | Drafted the keyword, professor and class number matching (typed text never goes into SQL) and tests/test_search.py | Set the search rules, reviewed and tested them |
| backend/routes/feedback.py, the Reviews and Support pages (reviews.html, support.html, js/pages/reviews.js, js/pages/support.js, js/feedback.js) | Drafted storage in feedback.db, validation, spam checks, rate limits, approval before a review shows, and tests/test_feedback.py | Set the rules (no accounts, reviews only after approval, what is stored), reviewed and tested them |
| Admin reader (`GET /api/admin/feedback` with kind, days and limit) | Drafted the read-only endpoint, its tests and the README commands | Asked for it, reviewed and tested it |
| scripts/import_catalog_majors.py, scripts/check_live_majors.py, scripts/coverage_report.py | Drafted the catalog reader (discover programs, download with the robots.txt crawl delay, stage, promote), the check that loads every live major, the coverage report, and tests/test_catalog_import.py | Saved the catalog pages, set the rule formats, reviewed the staged majors and decided which go live |
| Other tests (tests/test_page_lists.py, tests/js/) | Drafted them with the code they test | Ran them and checked failures |
| Code review and small improvements (Nov 25 and 26) | A read-only review with timings on copies of the database, then small fixes: the professor filter query, ANALYZE at build, the conversion report count, an HSTS header, and these docs | Asked for both, chose which fixes to make, reviewed them |
| data/ge/parse_ge_guide.py | Drafted the GE list parser | Reviewed it and checked the output against the catalog |
| frontend/ (HTML, CSS, JS) | Drafted the pages, the GE area picker, the cart, and the combined filters | Directed the layout and behavior (GE area groups, filters that apply together) and tested it in the browser |
| Deployment and visit tracking (Dockerfile, app settings, backend/routes/analytics.py, frontend/js/track.js, tests/test_smoke.py) | Drafted the Docker setup, production settings and security headers, the anonymous visit counting on both ends, and the smoke tests | Set the requirements and privacy rules, directs the work, and reviews and tests it |
| Frontend v2 and majors (frontend/ pages and js/ modules, backend/routes/majors.py, majors tables and loader, tests/test_majors.py) | Claude Code drafted the multi-page frontend (My Major, GE, Search, My Schedule, Home), the week calendar, the plans store, the majors endpoints and their tests, re-implementing a few ideas from Sharif and Noor's frontend | Wrote the product plan and rules, supplied the majors data, directs the work, and reviews and tests it |
| Debugging | Helped find and fix bugs (for example, the 1B button showing every GE class) | Spotted most of the problems while testing, reported them, changed some of the code directly, and checked the fixes |
| data/placeholder/generate_placeholder_data.py | Wrote the placeholder data generator | Used it for early testing |
| README.md, this file, the technical document, the slides, the presentation script | Drafted them | Revised them and made the final versions |

Claude also helped plan the project scope, the stack, and the team task split.

`EzClass_Major_Catalog_Reader_Task_For_Claude_Code.md` at the repo root is the
task description Claude Code worked from when it built the catalog reader. It
is kept in the repo for transparency.

## What the team changed or added

| Name | What they did |
| --- | --- |
| Mehar Buttar | Led the project. Code, technical document, and the final presentation and scripts, built from Claude's first drafts and revised by Mehar. Reviewed and tested the code |
| Matthew Chung | Gathered and cleaned the class data |
| Malaika Malik | Finished the team site that Mehar started (with Michelle) |
| Michelle Khaliqi | Finished the team site that Mehar started (with Malaika) |
| Sharifullah Sharifi | Drafted early presentation scripts (Mehar wrote the final versions) |
| Noor Hamdard | Drafted early presentation scripts (Mehar wrote the final versions) |

## What we verified ourselves

On the earlier data (the team workbook, October to Nov 4, 2026; these numbers
describe that data, not the live site now):

- Ran the app locally and used the Search page, the GE Scheduler, and the cart in the browser.
- Loaded the first real data: 559 sections from 145 courses.
- Rebuilt the importer for the cleaned Spring 2027 workbook (2,284 sections):
  several meetings, professors and seat numbers per row, online-only and
  hybrid sections, sections with no schedule entered yet, per-section titles
  for special topics, inactive sections instead of deletes, a report of every
  run, and a coverage report of required courses with no sections. The
  calendar, preview, conflict check and section lists now work per meeting.
- Checked the GE filters against counts we could confirm on that data: 425 GE sections total, 78 in area 1B, and 65 in 1B on Wednesdays.

Still true now:

- The area filter and the day filter apply together.
- The conflict check reports overlapping classes, and not back-to-back classes or the same time on different days.
- Since Nov 10 the live data is the registrar's export: 5,520 sections. `scripts/check_live_majors.py` loads all 58 live majors through the live API after each deploy.
