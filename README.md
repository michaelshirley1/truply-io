<h1 align="center"><img src="https://www.truply.io/favicon.svg" alt="" width="32" valign="middle" /> Truply</h1>
<p align="center">
  <a href="https://www.truply.io"><img alt="Try it at truply.io" src="https://img.shields.io/badge/Try_it-truply.io-1a1a1a"></a>
  <img alt="Free" src="https://img.shields.io/badge/price-free-2e7d32">
  <img alt=".NET 10" src="https://img.shields.io/badge/.NET-10-512BD4">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-61DAFB">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5.9-3178C6">
</p>

<p align="center">
  <a href="https://www.truply.io"><img alt="Truply: your own words, tailored to every job. Upload your experience once. Paste any job. No AI rewrites. No made-up bullets. Free." src="https://www.truply.io/og-image.png" /></a>
</p>


Upload your real experience once. Paste any job. Get a tailored CV and cover letter that reuse **your own words**,
not AI-generated fluff.

**[Get started free at truply.io →](https://www.truply.io)**

---

## How it works

1. **Bank your real experience.** Upload the CV you already have (Word, PDF, text, Markdown or JSON). Every line
   is split out and tagged with the skills it names. You only build this once.
2. **Paste any job.** Drop in a link from LinkedIn, Greenhouse, Lever, Workday and more, or paste the advert.
   Truply finds the skills it asks for and picks the lines you wrote that prove them, word for word.
3. **See why, then send.** Every line shows which of the job's terms it matched. Swap, pin or drop anything,
   then download a CV and cover letter that sound like you, because they are you.

## Why not an AI rewriter?

| AI rewriters | Truply |
| --- | --- |
| Rewrite your achievements in their own words | Uses the lines you wrote, word for word |
| Can invent skills, numbers and results you never had | Never adds a claim you didn't make |
| Every CV sounds like every other AI CV | Sounds like you, because it is you |
| You have to fact-check your own CV | Shows exactly why each line was picked |

Nothing you write is sent to an AI model. Matching is fast, deterministic and runs in your browser.

## Features

### Tailoring
- **Job wizard**: the listing on the left, with each requirement marked as covered, in your bank or missing.
  Your tailored CV and cover letter are on the right. Click a line to see why it was picked, and swap it with one key.
- **ATS keyword check**: a match score for every job, showing the skills that are on your CV, in your bank but
  left out, or missing entirely. Exported PDFs are real text that applicant tracking systems can read.
- **Reads job links** from LinkedIn, Greenhouse, Lever, Workday, Ashby and company careers pages. A browser
  extension sends any job straight to the wizard.
- **Fits the page**: set a target of one to five pages and the weakest lines are trimmed until it fits.
  Pinned lines always stay.

### Writing a stronger CV

<p align="center">
  <img width="720" alt="A live strength meter under the line being typed" src="screenshots/line-meter.png" />
</p>

- **A strength meter on every line**: as you type, each achievement line is checked against the X-Y-Z rule:
  *did X, which led to Y, measured by Z*. You get one clear tip at a time, like *"Add a number: how much,
  how many, how fast"*.
- **CV strength score**: not a job match, but how complete your CV is and how well your lines show impact.
  Click any weak line to jump straight to it.
- **A guide for your first CV**: pick a template, then step through details, summary, experience, X-Y-Z lines,
  education and skills, with before-and-after examples for each.

<p align="center">
  <img width="48%" alt="CV strength breakdown" src="screenshots/cv-strength.png" />
  <img width="48%" alt="Picking a template for a new CV" src="screenshots/templates.png" />
</p>

### Documents
- **Cover letters from your own sentences**: write letter sentences once and tag them. Truply picks the ones
  that fit each job and fills in the company, role and hiring manager.
- **Job applications**: pair a CV with a cover letter. Paste the job once and both tailor to it.
- **Nine templates, plus your own**: switch in one click and your content stays put. Change fonts, colours,
  spacing, margins, bullets and page size.
- **Edit right on the page**: click any line to change it, drag to reorder and undo anything. It saves as you
  type, even offline.
- **Import and export**: bring in Word, PDF, `.txt`, `.md` or JSON. Export to PDF, Word or Markdown.

## Built with

| | |
| --- | --- |
| **Frontend** | React 19, TypeScript, Vite, SCSS, hosted on Vercel |
| **Backend** | .NET 10 Web API, PostgreSQL, Docker on Render |
| **Auth** | Supabase |
| **PDF export** | Headless Chromium, so the PDF matches the preview exactly |
| **Testing** | Vitest, xUnit, Playwright |
| **Extras** | A Chrome extension that reads job pages, and local-first saving with an offline queue |

Some engineering highlights:
- **Tailoring runs entirely in the browser**, so the CV re-tailors as you type with no network round trip.
- **Deterministic keyword matching**, tuned on real listings: synonyms (Confluent → Kafka, AKS → Kubernetes),
  requirement weighting, and lines that say the same thing in different words grouped as versions.
- **Instant editing**: every change applies at once and saves in order in the background, with temporary ids
  remapped when the server replies.

## About this repo

Truply's source code is private. This repo is a showcase of the product. To try it, head to
**[truply.io](https://www.truply.io)**; it's free.

Feedback, bugs or ideas? [Open an issue](../../issues).
