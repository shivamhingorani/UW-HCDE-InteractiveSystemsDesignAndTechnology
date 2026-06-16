# HCDE 310: Interactive Systems Design and Technology

**Institution:** University of Washington  
**Term:** Autumn 2020

---

## About the Course

HCDE 310 is a practical introduction to programming for human-centered design and technology — taught in Python, grounded in real data, and oriented from the start toward building things that do something useful. The course moves quickly from syntax to application: within the first few weeks, code is already reading files, processing structured text, and producing meaningful output.

The assignments form a coherent progression. Early work builds the core vocabulary — lists, strings, dictionaries, functions, files — applied to a corpus of real Slack data from the course channel. The middle of the course introduces object-oriented design, JSON, and D3.js data visualization. The back half opens up the web: REST APIs, HTTP requests, JSON responses, and error handling. The course culminates in a final project built independently from scratch on a third-party API of the student's choosing.

---

## Topics Covered

### Python Fundamentals
The course opens with the mechanics of the Python runtime: running scripts from the terminal, calling and defining functions, assigning variables, and printing output. The first two assignments drill list and string indexing, slicing, `len()`, `for` loops, the accumulation pattern, conditional filtering, and file I/O with `open()` and `.rstrip()`. These are developed in the context of a practical problem: building a word-count utility and running it against real text corpora.

### Dictionaries and Structured Data
The second unit introduces Python dictionaries as the primary structure for counting and organizing information. Exercises cover the full set of dictionary operations — access, insertion, in-place update, `.get()` defaults, `in` membership testing, and iteration over key-value pairs. These mechanics are applied immediately to a multi-part feed processor that analyzes Slack data: classifying line types, counting posts and replies per author, computing word frequencies, and writing CSV output.

### Object-Oriented Programming and JSON
The OOP unit introduces classes, constructors, instance variables, methods, `__str__`, and inheritance — all in the context of modeling real Slack objects. A `Post` class and its `FilePost` subclass parse raw JSON message dictionaries; a `User` class wraps user records. Alongside this, a parallel track covers JSON: loading and navigating nested dictionaries from API responses, working with movie metadata and Slack thread JSON, and understanding when to use `json.load()` vs. `json.loads()`.

### Data Visualization
Visualization appears throughout the course in two forms. In HW3, a D3.js v4 horizontal stacked bar chart (`jff.html`) reads a CSV produced by the feed processor and renders contributor activity as an in-browser chart — requiring no Python, just data and a bundled library. In HW4, the Slack object model drives three standalone HTML pages: a user directory with avatars, an image gallery filtered to file attachments, and a reactions leaderboard. The final project produces an interactive Plotly candlestick chart with a Simple Moving Average overlay.

### RESTful APIs and Web Data
The API unit covers the full request cycle: encoding query parameters with `urllib.parse.urlencode()`, fetching remote data with `urllib.request.urlopen()`, parsing JSON responses with `json.loads()`, and handling HTTP and network errors with `try/except` and `urllib.error`. These techniques are developed through the Sunrise-Sunset.org API (no auth required), then applied to two independent third-party APIs — the Flickr API (photo search, `Photo` class with URL construction and list-comprehension tag parsing) and the Best Buy Developer API (product search with rate-limit handling).

### Final Project — SMA Calculator
The culminating project is a command-line stock analysis tool built on `yfinance` and Plotly. It accepts a ticker symbol, historical period, rolling window size, and output mode (`human` or `machine`), downloads OHLCV data from Yahoo Finance, computes a Simple Moving Average with a single pandas `rolling().mean()` call, and either opens an interactive candlestick chart in the browser or writes a CSV for downstream algorithmic consumption. The project arc — from an early sketch of an ML-based cooking music recommender to a pivot toward quantitative finance tooling — is documented in the `Project/` directory.

---

## Repository Structure

```
(310) Interactive Systems Design and Technology/
├── HW0/       Getting started: hello(), variables, volume computation
├── HW1/       Text processing: indexing, slicing, file I/O, word counter
├── HW2/       Dictionaries and functions: Slack feed processor
├── HW3/       OOP, JSON, and output: classes, JSON parsing, D3.js chart
├── HW4/       Slack visualization: User/Post/FilePost classes, HTML output
├── HW5/       RESTful APIs: Sunrise-Sunset API exercises, Best Buy API app
├── HW6/       Flickr API: Photo class, search and rank, HTML visualization
└── Project/   Final project: SMA Calculator CLI (yfinance + Plotly)
```

Each homework directory is a public submodule containing a `README.md` and a private `src/` submodule with the source code. The `Project/` directory contains pre-work documents (`P0`–`P2`, resource writeup) alongside the final `P3/` implementation.

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Runtime for all assignments and the final project |
| `urllib` (stdlib) | HTTP requests and JSON parsing for REST API work |
| `json` (stdlib) | Parsing and serializing JSON API responses |
| `argparse` (stdlib) | CLI argument parsing in the final project |
| `yfinance` | Live and historical stock data from Yahoo Finance |
| `pandas` | DataFrame manipulation and rolling SMA computation |
| Plotly | Interactive candlestick + SMA chart (final project) |
| D3.js v4 | In-browser SVG bar chart for Slack contribution data (HW3) |
| HTML / CSS | Output format for Slack data visualizations (HW3, HW4) |
| Flickr API | Photo search and metadata (HW6) |
| Best Buy Developer API | Product search and pricing (HW5 application) |
| Sunrise-Sunset.org API | REST API exercises (HW5) |
