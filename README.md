# Resume Studio

English | [简体中文](README.zh-CN.md)

Write resumes, tune layouts, and export PDFs directly in your browser. No account required—your content and photo stay on your device.

[Open Online](https://coolgiserz.github.io/resume-studio/) · [Download Single-File Edition](https://github.com/Coolgiserz/resume-studio/raw/refs/heads/main/index.html)

## Start a Resume

1. Choose a storage mode and start from a blank resume, or search **Role Templates** by category, role, or skill. Includes 40 role examples and writing guides across 12 industry families, plus 5 career scenarios (new graduate, career switch, management track, freelance, and return to work) that tailor section order and tips.
2. Fill in your work and project experience, pick from 9 layouts, reorder sections, and preview pagination in real time. Power users can also edit the YAML configuration directly.
3. Select a target region, review paper size, section headings, and page breaks, then export to PDF.

For example, when preparing an English resume for the US from the Chinese UI, set the target region to **United States**: paper size switches to Letter and section headings switch to English, while your written experience keeps its original text.

## How Data Is Saved

| Scenario                             | Storage Mode         | Notes                                                                                          |
| ------------------------------------ | -------------------- | ---------------------------------------------------------------------------------------------- |
| Personal computer, editing over time | Save in this browser | Reopen the same URL in the same browser to continue. Clearing site data may erase your drafts. |
| Shared computer or one-off editing   | This session only    | Drafts live only in memory. Export a PDF or download a backup before refreshing or closing.    |

**Use PDF for applications, and JSON for continuing later.** Click **Back up** to download a JSON file containing your resume content, photo, and layout settings. Import it on another device or browser to pick up where you left off.

## Offline Use & Self-Hosting

Download `index.html` and open it directly in any modern browser to work completely offline. The editor, templates, fonts, and PDF exporter are all bundled inside that single file. To self-host, place `index.html` on any static web server—no backend or database required.

## Privacy Notice

The editor never uploads your resume. Browser drafts and downloaded JSON backups are not separately encrypted, so store them carefully. When used online, the static hosting provider may record standard access logs. Because pages under the same origin share browser storage, use a dedicated subdomain if you self-host.

Do not upload personal resumes, photos, or backup files to public repositories. Redact personal information before reporting an issue.

## License

This repository distributes the ready-to-use static release. Original code and templates are licensed under the [MIT License](LICENSE); font and third-party notices are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
