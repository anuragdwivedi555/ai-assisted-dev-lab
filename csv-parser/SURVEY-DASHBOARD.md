# Class Survey Explorer

A small, dependency-free website for exploring the class survey in `Class survey.csv`. The dashboard is implemented in `index.html` with plain HTML, CSS, and JavaScript; it does not upload data to a service or require a build step.

## Run the website

Browsers generally block `fetch()` when an HTML page is opened directly as a `file://` URL. Start a local static web server with the `csv-parser` directory as its working directory, then open the address shown by the server (for example, `http://localhost:8000`). The page and CSV need to remain together in this folder.

With Python 3 installed, run `python3 -m http.server 8000` from this directory. Stop the server with Ctrl+C.

## What the dashboard includes

- **Class overview:** response count, number of normalized programming languages, percentage using AI coding tools ("Yes" or "Sometimes"), and number of represented sections.
- **Interactive class insights:** ranked horizontal bars for programming languages, favorite food, IPL teams, drinks, and music apps. Multi-language and multi-app answers are counted once for each listed choice. The chart shows up to eight most common choices.
- **Class favorites:** most-mentioned food, language, and IPL team, including pick counts.
- **Respondent browser:** searchable respondent list with filters for section, programming language, food, and AI-tool use.
- **Full respondent profiles:** select a person to see all survey fields grouped into About, Tech life, Daily routine, and Off the clock. Use the previous/next buttons or the left/right arrow keys to browse the currently filtered results.
- **Responsive layout:** adapts from desktop to tablet and mobile widths.

## Data handling notes

- The source file is loaded in the browser from `Class survey.csv` in this folder using a small CSV parser that supports quoted fields, commas in quoted answers, and escaped quotes.
- Respondents are labeled by their original CSV row order (Respondent 001, 002, ...); no names are inferred. Submission timestamps are intentionally omitted from the interface.
- Blank answers display as **Not shared** in profiles and are omitted from category counts.
- Language labels are normalized for common capitalization variants (for example, `c` becomes `C`, `python` becomes `Python`, and `may be c` becomes `C`). Answers such as `Python and C` count toward both languages.
- Music app multi-select answers are split on semicolons, matching the source CSV.
- Other open-ended answers are not aggressively merged; spelling variants may appear separately in charts.
- The dashboard only reads the local CSV. It does not modify the source file or send responses to a server, but anyone with access to the page and CSV can browse the row-level answers. Share them only with the class's consent.

## Files

- `index.html` — dashboard layout, styles, CSV parsing, data summaries, filters, and respondent profiles.
- `Class survey.csv` — original survey data; left unchanged.
