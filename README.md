# CRAMBA Fillable Forms Starter

A lightweight, vanilla web app starter designed for embedding into Squarespace.

## What is included

- Simple homepage menu that links to individual form pages.
- Placeholder pages for:
  - Expense Report
  - Check Request
  - Create Invoice
- Shared CSS with CRAMBA-inspired visual direction.
- Starter JavaScript files, including a basic print-to-PDF helper for future form pages.
- Print stylesheet baseline for US Letter size (8.5 x 11 inches).

## Project structure

```text
.
├── assets
│   ├── css
│   │   └── styles.css
│   └── js
│       ├── app.js
│       └── pdf-export.js
├── forms
│   ├── check-request
│   │   └── index.html
│   ├── create-invoice
│   │   └── index.html
│   └── expense-report
│       └── index.html
├── index.html
└── README.md
```

## Running locally

Open index.html in your browser.

## Letterhead image

Place your logo image at:

- assets/img/cramba-letterhead.png

The homepage and all form pages already include this image in a letterhead section.

## Squarespace embedding approach

- Option 1: Host this folder on a static host and embed via iframe in Squarespace.
- Option 2: Paste page-specific HTML/CSS/JS into Squarespace Code Blocks for each page.

## Next phase

- Build each form with input validation and layout.
- Add an Export as PDF button in each form page that calls window.print().
- Fine-tune print styling to ensure clean one-page or multi-page letter output as needed.
