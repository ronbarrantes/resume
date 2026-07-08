# Agent Notes

This directory contains a print-focused HTML resume. The goal is to tailor resume content for specific job descriptions while preserving the current PDF-style layout.

## Source And Derived Files

- `resume_base.html` is the source template. Do not edit it when tailoring a resume for a specific job unless the user explicitly asks to update the base resume.
- For each job-specific resume, copy `resume_base.html` to a new derived file and edit only the derived file.
- Use lowercase ASCII filenames with underscores: `resume_{company}_{role}.html`.
- Examples:
  - `resume_amazon_swe.html`
  - `resume_stripe_frontend.html`
  - `resume_microsoft_react_engineer.html`
- Name generated PDFs to match the derived HTML file, such as `resume_amazon_swe.pdf`.
- If the company or role name is long, shorten it while keeping it recognizable.

## Resume Editing Rules

- Keep resume HTML files self-contained unless explicitly asked to split CSS or content.
- Preserve the `.page` sections. They control the manual print pagination.
- Preserve the print CSS, especially `@page`, `.page`, `break-after`, and `page-break-after`.
- Prefer editing resume text over changing layout or global typography.
- Keep the resume truthful. Do not invent employers, dates, tools, metrics, credentials, or experience.
- Tailor wording toward the job description by emphasizing relevant existing experience.
- If a tailored version overflows, rebalance content across `.page` sections so page breaks happen at sensible section or role boundaries. Shorten lower-priority bullets when that produces a better resume, but do not force the resume to stay at a fixed page count.
- Keep links, contact information, company names, role dates, and education dates accurate unless the user explicitly provides updates.
- Do not use em dashes or en dashes. Use commas, periods, parentheses, colons, or simple ASCII hyphens instead.

## Print Verification

After meaningful edits to a derived resume HTML file, verify that browser print/PDF output still works:

- The output should be US letter size.
- The resume does not have to remain 3 pages. Prefer a clean, readable document over preserving the current page count.
- Page breaks should remain intentional and should not split a role, project, education entry, heading, or bullet list awkwardly.
- The current baseline page breaks are:
  - Page 1: header, summary, selected impact, technical skills, projects.
  - Page 2: professional work experience through the second Microsoft Azure role.
  - Page 3: ProtaLabs and education.

Suggested verification command on this machine:

```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --headless --disable-gpu --no-pdf-header-footer --print-to-pdf=/tmp/resume-html.pdf file:///Users/ron/workspace/resume/resume_amazon_swe.html
pdfinfo /tmp/resume-html.pdf
```

Suggested Ubuntu Server command:

```bash
chromium --headless --disable-gpu --no-pdf-header-footer --print-to-pdf=resume_amazon_swe.pdf file://$PWD/resume_amazon_swe.html
pdfinfo resume_amazon_swe.pdf
```

## Google Docs And Drive

- Prefer generating the PDF directly from Chrome or Chromium, then uploading the PDF to Google Drive.
- Google Docs can reflow imported HTML and may change spacing, fonts, links, or page breaks.
- If the user needs a Google Docs version for editing, expect layout drift and verify the final PDF export again.
