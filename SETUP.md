# GitHub profile package

This package contains two separate outputs:

1. `README.md` and `assets/profile-banner.gif` — designed for the GitHub profile README.
2. `website/` — a full-motion portfolio preview using CSS, Three.js and GSAP.

## What was verified

The LinkedIn URL supplied for this task publicly describes a B.Tech student at NITK, an aspiring software engineer/web developer, a completed web-development internship with InAmigos Foundation, and training records for Python/DSA, Google AI Essentials and Google Prompting Essentials. The profile content uses only a small selection of that information.

The GitHub username could not be independently verified. No repositories, commit totals, language totals, contribution counts, or project descriptions have been invented.

## 1. Set the GitHub username

Open `config/profile.js` and set:

```js
githubUsername: "your-exact-github-username"
```

Use the username from your actual public GitHub profile URL. Do not put your password or a personal access token anywhere in this package.

The website then reads public data from GitHub's unauthenticated API: profile details, public repositories, repository language totals, and recent public events. It also displays a contribution-calendar image from a public chart service. It does not sign in or change anything on your account.

For `README.md`, replace each occurrence of `YOUR_GITHUB_USERNAME` with the same exact handle. The profile statistics and charts are third-party image services and may occasionally be unavailable or rate-limited.

## 2. Preview the animated website

The site uses remote CDN copies of Three.js and GSAP, plus Google Fonts. Internet access is needed for those libraries and for GitHub's public API. No server or build step is required.

From this folder, run a local static server (for example, Python's built-in server):

```bash
python -m http.server 8000
```

Open `http://localhost:8000/website/` in your browser. Keep the `config/` folder beside `website/`; the HTML loads `../config/profile.js`.

If you open the HTML directly as a `file://` URL, browser module and network restrictions may prevent the 3D artwork from loading. Use the local server instead.

## 3. Put the README on GitHub manually

GitHub displays a profile README when there is a public repository whose name exactly matches the GitHub username and which contains a root `README.md`. Copy the approved `README.md` and `assets/profile-banner.gif` into that repository only after reviewing them.

Nothing in this package has been published, committed, pushed, or copied into your GitHub account.

## Accuracy notes

- Python, JavaScript, HTML and CSS are included as learning areas based on publicly listed training records. They are not described as expert-level skills.
- The GitHub language chart measures source-code bytes detected in selected public repositories. It does not prove personal proficiency.
- The GitHub public Events API is a limited recent-event feed. It is not a lifetime commit counter and can omit private activity.
- Contribution charts may use third-party services. GitHub's own profile page remains the source of truth for its native contribution graph.
- No fake contribution graph, commit totals, project achievements, or repository data are included.

## Design notes

The visual direction uses a restrained graphite, warm ivory, sage and clay palette; editorial typography; a measured grid; one custom animated banner; sparse 3D point connections; and short GSAP entrances. The layout avoids repeated generic cards, fake terminal output, made-up activity, oversized badge walls and artificial skill scores. Motion respects `prefers-reduced-motion` and the page remains readable if WebGL is unavailable.

The visual approach is informed by the quality principles in [Nutlope/hallmark](https://github.com/Nutlope/hallmark): make intentional choices, keep the work legible, avoid invented facts, and test responsiveness and accessibility. This package does not install or execute Hallmark's scripts.

## Safety and account boundary

This is a local draft. It does not ask for credentials, connect to your account, install a GitHub app, edit settings, modify repositories, commit, push, deploy, or publish anything.
