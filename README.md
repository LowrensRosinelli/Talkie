# Talkie — CSS Frameworks Course Assignment :D

This branch contains my Noroff **CSS Frameworks** course assignment for **Frontend Development**.

## What was done
- Implemented **Tailwind CSS (v4)** using **npm** (no CDN).
- Styled **three pages** of the existing JS2 project using Tailwind.
- Ensured the UI is **responsive** across mobile, tablet, and desktop.
- Included a page with a **form using HTML validation** (login form).

## Styled pages (Tailwind)
- `html/index.html` (login/register UI + form validation)
- `html/feed.html`
- `html/profile.html`

## Tech / Setup
Tailwind is compiled from a source file into a build output file:

- Source: `css/tailwind.css`
- Output: `css/tailwind-build.css`

Custom reusable classes are defined in `css/tailwind.css` using `@layer components` (e.g. `.btn-primary`, `.card`, `.input`).

## How to run
Install dependencies:

```bash
npm install

npm run build

Notes

Tailwind is installed via npm and compiled locally using the scripts above.

No Tailwind CDN links are used.

Have fun  :) 
