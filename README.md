# Mock MP

Mock MP is a Hindi-first, browser-based exam practice portal for Madhya Pradesh recruitment examinations, including MP ESB, CPCT, and MPPSC. The repository contains self-contained HTML mock-test applications for multiple subjects, with no build step or application server required.

## Features

- Subject-specific mock-test pages for MP ESB and related competitive exams
- Hindi and English interface support on the portal
- Timed tests and practice modes
- Question navigation palettes
- Answer review and result scorecards
- Saved practice progress and best scores through browser `localStorage`
- Printable results
- Multiple light and dark themes
- Responsive layouts for desktop and mobile browsers

## Available Mock Tests

| Page | Subject | Highlights |
| --- | --- | --- |
| [MP GK](mpgk.html) | Madhya Pradesh General Knowledge | 840 PYQs |
| [MP Dams & Rivers](mpbandh.html) | MP geography and GK | Exam-oriented practice set |
| [Current Affairs](current%20affairs.html) | MP and national current affairs | 2026-focused questions |
| [Reasoning](reasoning.html) | Logical and verbal reasoning | 2,100+ PYQs |
| [Computer](computer.html) | Computer awareness | 16 modules and 2,095+ MCQs |
| [Science](science.html) | Physics, chemistry, and biology | 1,105 PYQs |
| [Hindi](hindi.html) | Hindi grammar and literature | Topic-wise practice |
| [Mathematics](maths.html) | Arithmetic and advanced maths | Topic-wise practice |
| [General Management](general_management.html) | General management | CBT-style mock test |

The landing page ([`index.html`](index.html)) discovers HTML mock-test pages in the repository and presents them as searchable, filterable cards.

## Run Locally

This project uses plain HTML, CSS, and JavaScript. It does not require npm, Node.js, or a backend.

### Option 1: Open the HTML file

Open [`index.html`](index.html) directly in a modern browser.

> The landing page requests the GitHub repository contents API to discover test pages. Some browser security configurations may restrict API access for `file://` pages, so a local HTTP server is recommended.

### Option 2: Use a local HTTP server

From the repository root:

```bash
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

Any static file server can be used instead.

## Project Structure

```text
.
├── index.html               # Landing page and test catalog
├── computer.html            # Computer awareness CBT
├── current affairs.html     # 2026 current affairs mock test
├── general_management.html  # General management CBT
├── hindi.html               # General Hindi CBT
├── maths.html               # Mathematics mock test
├── mpbandh.html             # MP dams and rivers GK test
├── mpgk.html                # Madhya Pradesh general knowledge CBT
├── reasoning.html           # Reasoning mock test
└── science.html             # Science and biology CBT
```

## Technology

- HTML5
- CSS and Tailwind CSS via CDN
- Vanilla JavaScript
- Google Fonts
- GitHub Contents API for landing-page test discovery
- Browser `localStorage` for preferences and practice history

An internet connection is needed for CDN-loaded styles, fonts, and landing-page repository discovery.

## Adding a Mock Test

1. Create a new self-contained HTML page in the repository root.
2. Use a lowercase or descriptive filename ending in `.html`.
3. Optionally add subject metadata to the `customInfo` object in [`index.html`](index.html).
4. Use the landing-page development server to verify that the new page is discovered and opens correctly.

Pages are discovered automatically from repository HTML files, except `index.html` and `deshboard.html`.

## Contributing

Contributions are welcome. Before submitting a change:

- Test the page in desktop and mobile browsers.
- Verify that timers, navigation, scoring, and answer review work correctly.
- Preserve Hindi text encoding and responsive behavior.
- Keep new test pages as self-contained static HTML when practical.
