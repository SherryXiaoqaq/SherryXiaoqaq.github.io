# Xiaoyu Liu Personal Homepage

A clean academic + builder portfolio inspired by the structure of Jun-CEN/Jun-CEN.github.io, but customized to put more emphasis on projects, development work, and engineering experience than on publications.

## Files

```text
xiaoyu-homepage/
├── index.html
├── styles.css
└── assets/
    └── profile.jpg
```

## Preview locally

The simplest way is to open `index.html` directly in a browser.

For a local web server:

```bash
cd xiaoyu-homepage
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Before publishing

1. In `index.html`, replace `YOUR_GITHUB_USERNAME` with your real GitHub username.
2. Optionally add LinkedIn / Google Scholar / CV links in the hero section.
3. Add real screenshots to your project cards later if you have them.
4. When you have personal game/app/AI side projects, copy the commented `PERSONAL SIDE-PROJECT TEMPLATE` card and replace every placeholder with real information.
5. If you want a public CV link, export a privacy-safe PDF first; avoid publishing a version containing information you do not want public.

## Publish with GitHub Pages

Create a repository named:

```text
YOUR_GITHUB_USERNAME.github.io
```

Upload the contents of this folder to the repository root and push to the default branch. GitHub Pages user sites use the `<username>.github.io` repository naming convention.

## Current customizations

- Contact email: `18186198406@126.com`
- Removed Honors & Awards, Leadership & Service, and Skills sections.
- Education now includes Peking University, Shanghai Jiao Tong University, No. 1 High School Affiliated to Central China Normal University, Wuluolu Experimental Junior High School, and Primary School Attached to Central China Normal University.
- The education section currently uses clean school-mark badges rather than unverified official crest files. Official school logos can be dropped into `assets/` later and swapped in without changing the section layout.
