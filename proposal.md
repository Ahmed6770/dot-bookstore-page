# Dot Bookstore: Website Overhaul Proposal

Author: Ahmed Mamdouh · Group 1 · January 1, 2027

## 1. Today's site

The live page (`https://ahmed6770.github.io/dot-bookstore-page/`) is a basic static starter with a hero header, empty `<main>`, and a footer. Three issues stand out:

* **SEO (90):** `index.html` has no `<meta name="description">`.
* **Best Practices (96):** Missing `favicon.ico` causes a 404 console error.
* **Missing features:** `<main>` is empty with no catalogue or "Notify me" form.

## 2. Lighthouse audit

| Category | Score | Top Finding | Fix |
| :--- | :---: | :--- | :--- |
| Performance | 100 | Fast now (LCP 0.9 s), no book images yet | Use compressed WebP images and lazy-loading |
| Accessibility | 100 | Passes starter HTML, no images/forms yet | Keep good contrast, labels, and image `alt` text |
| Best Practices | 96 | Missing `favicon.ico` logs a 404 error | Add `favicon.ico` in `index.html` |
| SEO | 90 | Missing `<meta name="description">` | Add a clear `<meta name="description">` |

[images/lighthouse-before.png]

## 3. Goals

* Keep **Performance 90+ on Mobile** (LCP under 2.0 s) after adding book covers.
* Reach **SEO 100** by adding meta descriptions and proper headings.
* Reach **Best Practices 100 and Accessibility 95+** with HTTPS, a favicon, and `alt` text.

We will also re-run Lighthouse on mobile after each phase to make sure scores stay above target.

## 4. Proposed site

* **Home & About (Static):** Fast HTML and CSS since store info rarely changes.
* **Book Catalogue (Full-Stack):** API and database so staff update stock easily.
* **"Notify Me" Form (Full-Stack):** HTTPS `POST /api/leads` so sales can manage leads.

## 5. Tools

HTML, CSS, and JavaScript for the front end; Node.js/Express API and PostgreSQL for the back end; Git, GitHub, and GitHub Pages for workflow and hosting.

## 6. Plan

* **Phase 1:** Fix SEO/favicon and build the mobile layout and About page.
* **Phase 2:** Build the books database, search API, and catalogue page.
* **Phase 3:** Add the "Notify me" form, sales lead management, and launch.

## 7. How we work

Every change goes on a new branch from `main`, opens a pull request, gets reviewed and fixed if needed, and then merges into `main`.

## 8. Risks

* **Heavy cover images hurting speed:** Compress to WebP and check Lighthouse on PRs.
* **Scope creep delaying launch:** Ship Phases 1 to 3 before adding extra features.

## Part A answers

### 1. Explain or compare
A static site (HTML and CSS on GitHub Pages) fits the About page best because its content rarely changes and loads fast on phones. A full-stack web app (front end, API, and database) is needed for the searchable catalogue so staff can update books without editing HTML by hand. The "Notify me" form also needs a full-stack backend to save visitor leads safely over HTTPS and let sales track or delete them.

### 2. Spot the problem
First, the 2.4 MB hero photo causing a 7.8 s LCP (Performance 38) hurts mobile users on slow networks, and I would fix it by resizing and compressing it to WebP. Second, loading over plain `http://` (Best Practices 75) hurts every visitor because their data is not encrypted, and I would fix it by switching to HTTPS. Third, light grey text on white and missing alt text on book covers (Accessibility 72) hurt visually impaired users, and I would fix it by improving contrast and adding `alt` text to every image.

### 3. Plan
First, we should build the mobile static layout and About page, second build the catalogue API and database, and third add the "Notify me" form on top of out-of-stock books. Building in this order gives us a fast base first, then live stock, and finally lead capture linked to real books. Using Git and GitHub, each developer works on a separate branch from `main`, opens a pull request, and gets a review before merging so nobody loses or overwrites anyone else's work.