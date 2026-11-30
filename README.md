# The GitHub Workflow: Workshop Hub

[![Microsoft Learn Student Ambassador](https://img.shields.io/badge/Microsoft-Learn%20Student%20Ambassador-5E5E5E?logo=microsoft)](https://mvp.microsoft.com/en-US/studentambassadors)
[![Built with HTML](https://img.shields.io/badge/Built%20with-HTML5-orange?logo=html5)](https://developer.mozilla.org/docs/Web/HTML)
[![Made with JavaScript](https://img.shields.io/badge/Made%20with-JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A beginner-friendly workshop website that demonstrates the complete path from a local Git repository to a deployed website. It introduces Git fundamentals, GitHub collaboration, automated workflows, and cloud deployment using a small, dependency-free web application.

> **Audience:** students and first-time contributors
>
> **Prerequisites:** a web browser and a GitHub account
> **Time to run locally:** less than 5 minutes

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Using the Site](#using-the-site)
- [Workshop Flow](#workshop-flow)
- [Customization Guide](#customization-guide)
- [Deployment](#deployment)
- [Git and GitHub Commands](#git-and-github-commands)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

---

## Project Overview

This repository contains the source files for **The GitHub Workflow** workshop hub. The page presents the workshop topics and includes interactive examples that participants can modify and deploy.

The project intentionally uses only HTML, CSS, and browser JavaScript:

- no package installation is required;
- no build step is required;
- all files can be served directly by a static web server;
- core Git and deployment concepts remain easy to observe.

## Features

- **Responsive workshop landing page** for desktop and mobile screens
- **Workshop topic overview** covering Git, GitHub, GitHub Actions, and Azure
- **Live demo status** driven by a JavaScript constant
- **Expandable workshop checklist** with accessible button behavior
- **GitHub profile viewer** that retrieves public profile data through the GitHub REST API
- **Animated, lightweight interface** with no JavaScript frameworks or build tools

## Technology Stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Semantic page structure |
| CSS3 | Layout, responsive styling, and animations |
| Vanilla JavaScript | Interactions and API requests |
| GitHub REST API | Public user profile lookup |
| Font Awesome 6 | Interface icons |
| Git / GitHub | Version control, collaboration, and hosting |
| Azure Static Web Apps | Optional cloud deployment target |

The browser loads Font Awesome from a CDN. Internet access is therefore required for the icons and for GitHub API profile searches.

## Project Structure

```text
ul_workshop/
├── index.html    # Page structure and workshop content
├── script.js     # Interactive behavior and GitHub API integration
├── style.css     # Visual design, layout, and responsive rules
├── .gitignore    # Local files excluded from Git
└── README.md     # Project documentation
```

### File Responsibilities

**`index.html`**

Contains the page sections, icons, controls, status display, checklist, and profile viewer. It loads `style.css` and `script.js`.

**`style.css`**

Defines the global styles and responsive layout. It also includes entrance and hover animations.

**`script.js`**

Sets the demo status and workshop date, toggles the checklist, and sends requests to `https://api.github.com/users/{username}`.

**`.gitignore`**

Excludes operating-system files, editor settings, environment files, logs, dependencies, and build output.

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/precious-05/ul_workshop.git
cd ul_workshop
```

Or download the repository as a ZIP file from GitHub and extract it locally.

### 2. Start a Local Server

The site can be opened directly, but a local HTTP server is recommended.

**Using Visual Studio Code**

1. Install the **Live Server** extension.
2. Open the project folder.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

**Using Python**

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000` in a browser.

**Using Node.js**

```bash
npx serve .
```

Open the URL printed by `serve`.

### 3. Verify the Setup

Confirm that the workshop sections are visible and that the **Show Checklist** button expands the checklist. Then enter a public GitHub username, such as `torvalds`, and select **Fetch Profile**.

---

## Using the Site

### Live Demo Status

The status section reads its value from `DEMO_STATUS` in `script.js`:

```javascript
const DEMO_STATUS = "Deployed from local development";
```

Changing this constant changes the text shown in the status box after the browser reloads.

### Workshop Checklist

The checklist is hidden with the `hidden` CSS class. JavaScript toggles the class and updates the button label between **Show Checklist** and **Hide Checklist**.

### GitHub Profile Viewer

The viewer:

1. reads and trims the username entered in the input field;
2. sends a request to the public GitHub Users REST endpoint;
3. displays the avatar, name or username, bio, repository count, and follower count;
4. shows an error when the username is empty or does not exist.

GitHub's unauthenticated API rate limit applies. Excessive repeated searches may temporarily prevent new requests from succeeding.

---

## Workshop Flow

### 1. Understand Git

- Initialize a repository with `git init`.
- Inspect changed files with `git status`.
- Stage files with `git add`.
- Save changes with `git commit`.
- Review history with `git log`.

### 2. Connect GitHub

- Create a GitHub repository.
- Add the remote repository:

  ```bash
  git remote add origin https://github.com/<username>/<repository>.git
  ```

- Push the local branch:

  ```bash
  git push -u origin main
  ```

### 3. Collaborate

- Create a feature branch.
- Commit and push the branch.
- Open a pull request.
- Request and respond to review.
- Merge approved changes into `main`.

### 4. Automate

Add a GitHub Actions workflow that can validate or deploy the site after changes are pushed. A static site may not require a build process, but the workflow can still perform checks or trigger hosting deployments.

### 5. Deploy

Deploy the project to GitHub Pages or Azure Static Web Apps. GitHub Pages supports this repository directly because it contains standard static files.

---

## Customization Guide

### Change the Workshop Date

Update `WORKSHOP_DATE` in `script.js`:

```javascript
const WORKSHOP_DATE = "November 30, 2026";
```

### Change the Demo Status

Update `DEMO_STATUS` in `script.js`:

```javascript
const DEMO_STATUS = "Deployed with GitHub Actions";
```

Reload the page after saving the file.

### Change the Workshop Content

Edit the topic cards and section headings in `index.html`.

### Change the Visual Design

Edit variables, colors, spacing, layout, and breakpoints in `style.css`. The project has one mobile breakpoint at `768px`.

---

## Deployment

### GitHub Pages

1. Push `index.html`, `style.css`, and `script.js` to the `main` branch.
2. Open **Settings → Pages** in the GitHub repository.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select `main` and `/ (root)`.
5. Save and wait for GitHub Pages to publish the site.

The deployed URL will usually follow this format:

```text
https://<username>.github.io/<repository>/
```

### Azure Static Web Apps

Azure Static Web Apps can build and host the site from GitHub:

1. Create an Azure Static Web Apps resource.
2. Choose **GitHub** as the source.
3. Select this repository and the `main` branch.
4. Set the app location to `/`.
5. Leave the API location and build output location empty.
6. Review and create the resource.

Azure will create a GitHub Actions workflow in `.github/workflows/` and redeploy the site when changes are pushed.

No Azure credentials or secrets need to be stored in `script.js`.

---

## Git and GitHub Commands

### Basic Workflow

```bash
# Check repository status
git status

# Create a feature branch
git switch -c feature/improve-readme

# Stage all changes
git add .

# Create a commit
git commit -m "Improve workshop documentation"

# Push the branch
git push -u origin feature/improve-readme
```

### Sync with the Main Branch

```bash
git switch main
git pull origin main
```

Before starting new work, keep the local branch synchronized with the remote repository.

---

## Troubleshooting

### Icons Do Not Appear

Confirm that the browser is connected to the internet and that Font Awesome's CDN is not blocked.

### The GitHub Profile Viewer Returns an Error

- Verify that the username contains no extra spaces.
- Confirm that the profile is public.
- Wait if GitHub has temporarily rate-limited unauthenticated API requests.
- Open the browser developer console to inspect network errors.

### Changes Are Not Visible

- Save the edited file.
- Refresh the browser with cache bypass, such as `Ctrl+F5`.
- Confirm that Live Server or the local HTTP server is still running.
- Verify that changes were committed and pushed when testing a deployed site.

### Git Push Is Rejected

Run:

```bash
git status
git pull --rebase origin main
git push origin main
```

Resolve any conflicts reported by Git before pushing again.

---

## Contributing

Contributions are welcome. For a focused contribution:

1. Fork the repository.
2. Create a descriptive feature branch.
3. Make and test the smallest useful change.
4. Commit the change with a clear message.
5. Open a pull request explaining the motivation and result.

Suggested contributions include improving accessibility, correcting documentation, adding responsive layouts, or reducing API error cases.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for details.
