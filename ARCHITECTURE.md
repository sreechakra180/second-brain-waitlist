# Architecture: Second Brain Waiting List

## Overview

Before building a product, it helps to know who is interested. A one-page sign-up form that exports the list to Excel.

## Diagram

```mermaid
flowchart LR
  n0["Form<br/><small>Name and email</small>"]
  n1["Browser storage<br/><small>waitingList</small>"]
  n2["Counter<br/><small>Starts at an invented number</small>"]
  n3["Excel export<br/><small>SheetJS</small>"]
  n0 --> n1
  n1 --> n2
  n1 --> n3
```

## Components

| Component | Location | Responsibility |
|---|---|---|
| Page | `index.html` | Form, styles and script |

## Data flow

1. Enter an email
2. Save it in the browser
3. Update the counter
4. Export the list to Excel

## Key design decisions

- One file is easy to host anywhere

## Limitations and current status

**Status:** Completed - live tested locally

- The displayed count is invented (fakeCounterData): fix it before publishing
- Sign-ups stay in the visitor's own browser
