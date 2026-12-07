# Thapa Lab website

The Thapa Lab website, built with [Quarto](https://quarto.org) and published free on GitHub Pages.
**You do not need to install anything.** GitHub builds and publishes the site automatically every time you save a change.

---

## Part 1: Put the website online (one time, about 10 minutes)

### Step 1. Create a GitHub account
Go to <https://github.com> and click **Sign up**. Pick your username carefully: it becomes part of your web address.

### Step 2. Create a repository (a project folder on GitHub)
1. Click the **+** at the top right, then **New repository**.
2. **Repository name:** `thapalab`
3. Choose **Public**.
4. Leave everything else as it is and click **Create repository**.

Your website address will be: `https://YOUR-USERNAME.github.io/thapalab/`

### Step 3. Upload the website files
1. Unzip `thapalab-website.zip` on your computer.
2. On your new repository page, click the link **uploading an existing file**.
3. Open the unzipped `thapalab` folder, select **everything inside it** (not the folder itself) and drag it into the browser window.
4. Wait for all files to finish uploading, then click **Commit changes** at the bottom.

### Step 4. Add the publishing file
Folders that start with a dot are often hidden or skipped when uploading, so create this one by hand:

1. In your repository, click **Add file → Create new file**.
2. In the name box, type exactly: `.github/workflows/publish.yml`
   (typing each `/` creates a folder).
3. Open the file `publish.yml` from the unzipped folder (`thapalab/.github/workflows/publish.yml`) in Notepad or TextEdit, copy everything, and paste it into the big box. If you can't see the folder, copy the text from the box at the end of this README.
4. Click **Commit changes**, then **Commit changes** again.

### Step 5. Turn on GitHub Pages
1. In your repository, click **Settings** (top bar), then **Pages** (left menu).
2. Under **Build and deployment → Source**, choose **GitHub Actions**.

### Step 6. Publish
1. Click the **Actions** tab at the top of your repository.
2. If you see a green button asking you to enable workflows, click it.
3. Click **Publish website** on the left, then **Run workflow → Run workflow**.
4. Wait 2–4 minutes for the green check mark ✅.
5. Visit `https://YOUR-USERNAME.github.io/thapalab/`

From now on, every change you save on GitHub rebuilds the site automatically.

---

## Part 2: Edit the website (right in your browser)

1. Open a file in your repository (list below) and click the **pencil icon ✏️**.
2. Make your changes and click **Commit changes**.
3. Wait 2–4 minutes, then refresh your website.

| To change | Edit this file |
|---|---|
| Home page text | `index.qmd` |
| Team members, your bio, email | `team/team.qmd` |
| A project | `projects/<project-folder>/index.qmd` |
| Teaching | `teaching/teaching.qmd` |
| Lab manual | `culture/culture.qmd` |
| Protocols | `protocols/` files |
| Menu, footer, GitHub link | `_quarto.yml` |
| Colors | `styles.scss` (change `#2f6b3a`) |

**Find the placeholders:** in each file, look for text in `[square brackets]`, such as `[EMAIL]`, `[Name]`, `[Course title]`, `[GOOGLE_SCHOLAR_URL]`. Also replace `YOUR-USERNAME` in `_quarto.yml`.

### Add a photo
1. Open the `images` folder in your repository → **Add file → Upload files** → upload e.g. `thapa.jpg`.
2. In `team/team.qmd`, change `![](../images/thapa.png)` to `![](../images/thapa.jpg)`.

### Add a new project
1. Go to **Add file → Create new file**.
2. Name it `projects/05-short-name/index.qmd`.
3. Paste the text of an existing project's `index.qmd`, edit it, and set `order: 5`.
4. Optional: upload an image named `featured.png` into the same folder. Without one, the card simply shows no image.

### Add a new talk
Create `talks/2026_short-name/index.qmd` with:

```
---
title: "Talk title"
subtitle: "Event name, City, State"
date: 2026-03-15
---

Short description, and links to slides.
```

### Text formatting cheat sheet
```
## Heading
**bold**   *italic*
- bullet point
[link text](https://example.com)
![](../images/photo.jpg)
```

---

## If something goes wrong
- **Red ✗ in the Actions tab:** click it to see the error. It is usually a typo in the `---` section at the top of a file (check quotes and colons). Fix it and commit again.
- **Site shows 404:** make sure Settings → Pages → Source is **GitHub Actions**, and that a workflow run has finished with a green check.
- **Changes don't appear:** wait a few minutes, then hard-refresh (Ctrl+Shift+R, or Cmd+Shift+R on Mac).

---

## Text of `.github/workflows/publish.yml` (for Step 4)

```yaml
name: Publish website

on:
  push:
    branches: main
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build-deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Check out repository
        uses: actions/checkout@v4

      - name: Set up Quarto
        uses: quarto-dev/quarto-actions/setup@v2

      - name: Render website
        uses: quarto-dev/quarto-actions/render@v2

      - name: Upload website
        uses: actions/upload-pages-artifact@v3
        with:
          path: _site

      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```
