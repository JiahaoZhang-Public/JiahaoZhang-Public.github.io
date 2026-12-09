# Difference from Original Template

Original template: [RayeRen/acad-homepage.github.io](https://github.com/RayeRen/acad-homepage.github.io)

This repo keeps the original Jekyll base, but restructures homepage content into reusable, data-driven components. The biggest changes are in `Publications` and `Projects`.

## High-level Changes

- Replaced placeholder profile/content with Jiahao Zhang's academic content.
- Added sections: `Services` and `Projects`.
- Removed `Invited Talks`.
- Added profile photo and CV download in sidebar.
- Added project-page-safe path handling for GitHub Pages subpath deployment.
- Refactored publication rendering from hardcoded content to metadata + template.

## Publications: Original vs Current

### Original template behavior

- Publications are hardcoded in `_pages/about.md`.
- No shared publication metadata file.
- No status grouping or consistent badge system.
- No author truncation policy.
- No BibTeX copy interaction.

### Current behavior

- Data file: `_data/publications.yml`
- Groups: `_data/publication_topics.yml` (topic key, title shown, order)
- Renderer include: `_includes/paper_box.html`
- Homepage orchestration: `_pages/about.md`
- Grouping/order:
  - One group per topic; each group opens and closes, and one button opens or closes all.
  - A paper is listed once, under its first topic.
  - Inside a group: papers with `selected_order` first, then the others, the file's later entries first.

### Paper entry

- Cover on the left with a venue label on its corner (`ICLR 2026`, `arXiv`, `Under review`).
- Title, linked to `main_link` (else `pdf`, else `arxiv`).
- One line with every author and the venue. Own name in bold.
- Author marks:
  - `†` equal contribution
  - `*` corresponding author
- Link buttons, in this order, each shown only when the paper has it: `project`, `code` (a GitHub repository shows its star count), `models`, `demo`, `arxiv`, `slides`, `bibtex` (one-click copy via `assets/js/publications.js`).
- Styling: `.paper-box`, `.badge` and `.paper-link-buttons` in `assets/css/main.scss`.

## Projects: Original vs Current

### Original template behavior

- No dedicated `Projects` section or project card system.

### Current behavior

- Data file: `_data/projects.yml`
- Renderer include: `_includes/project_item.html`
- Homepage section: `# 🚀 Projects` in `_pages/about.md`
- Navigation entry in `_data/navigation.yml`

### Project card logic

- No author list is shown.
- Role-based ownership is explicit:
  - `Lead`
  - `Core`
  - `Participate`
- Card fields:
  - title
  - role/status/period
  - category/topic
  - tags
  - summary
  - links (current convention: `Web`, `Code`)
- Cover area:
  - Fixed 5:3 ratio with crop behavior.
  - Responsive layout (desktop cover/content split).

## Sidebar/Profile Changes

- Avatar uses `images/author/jiahao.jpg`.
- CV download link exposed from `_config.yml` (`author.cv`) and rendered in `_includes/author-profile.html`.

## GitHub Pages Subpath Safety

To support deployment under:
`https://jiahaozhang-public.github.io/Jiahao-Zhang/`

### Config

- `_config.yml`:
  - `url: "https://jiahaozhang-public.github.io"`
  - `baseurl: "/Jiahao-Zhang"`

### Path handling

Key assets/links were switched to `| relative_url` in:

- `_includes/head.html`
- `_includes/head/custom.html`
- `_includes/scripts.html`
- `_includes/masthead.html`
- `_includes/author-profile.html`
- `_includes/paper_box.html`
- `_includes/project_item.html`

This avoids local/online path mismatches (common issue on project pages where CSS/JS/images load locally but fail after push).
