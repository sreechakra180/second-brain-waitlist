# Second Brain Waiting List

A one-page sign-up form that exports the list to Excel.

<!-- demo:start -->
[![Watch the demo of Second Brain Waiting List](./demo-thumbnail.jpg)](https://drive.google.com/file/d/1QgRriOM4wczf46119ctcC45VwrWhXsPI/view)

**[Watch the video on Google Drive](https://drive.google.com/file/d/1QgRriOM4wczf46119ctcC45VwrWhXsPI/view)** (3:07, AI voice) · [Architecture](./ARCHITECTURE.md) · [Narration script](./DEMO_SCRIPT.md)

**Status:** Completed - live tested locally
<!-- demo:end -->

## The problem

Before building a product, it helps to know who is interested.

## What it does

- Email sign-up form
- Saved in the browser
- Export to Excel
- No server needed

## How it works

```mermaid
flowchart LR
    n00["Form<br/>Name and email"]
    n10["Browser storage<br/>waitingList"]
    n20["Counter<br/>Starts at an invented number"]
    n21["Excel export<br/>SheetJS"]
    n00 --> n10
    n10 --> n20
    n10 --> n21
```

## Components

| Part | Where | What it does |
|---|---|---|
| Page | `index.html` | Form, styles and script |

## Design decisions

- One file is easy to host anywhere

## Run it

```
Open index.html in a browser
```

## Built with

HTML, CSS, JavaScript, SheetJS

## Known limits

- The displayed count is invented (fakeCounterData): fix it before publishing
- Sign-ups stay in the visitor's own browser
