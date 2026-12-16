# Yu Ching — Occupational Therapy website

A plain GitHub Pages website. Home, About and Posts are Markdown files, so ordinary edits do not require changing the design code.

## Before publishing

GitHub Pages sites and public repositories are public. Before uploading, check that you are happy for everything in `about.md`, including your email address and personal history, to be visible to anyone.

## Put it on GitHub Pages

1. Create a GitHub account if you do not already have one.
2. Create a new **public** repository named `YOUR-USERNAME.github.io`.
3. Upload the **contents** of this folder to the repository. Do not upload only the zip file, and do not put everything inside another folder.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, then select the `main` branch and `/ (root)`.
6. Wait a few minutes, then open `https://YOUR-USERNAME.github.io/`.

## Edit Home or About

Open `index.md` or `about.md` on GitHub, click the pencil icon, change the text, then click **Commit changes**. GitHub Pages rebuilds the site automatically.

## Add a post

1. Open the `_posts` folder on GitHub.
2. Choose **Add file → Create new file**.
3. Name it like `2026-12-16-why-no-cref.md`. The date and short title in the filename are important.
4. Start the file with:

   ```yaml
   ---
   layout: post
   title: "Why no CREF?"
   summary: "One short sentence about the post."
   ---
   ```

5. Write the post below that block in Markdown.
6. Click **Commit changes**. It will appear on Home and Posts automatically.

The file in `_drafts/why-no-cref.md` is only a fill-in template and is not published. Copy your finished text into a dated file in `_posts` when you are ready.

## Markdown cheat sheet

```markdown
## A heading

**Bold text** and *italic text*

- A bullet point
- Another bullet point

> A quotation

[Link text](https://example.com)

![Image description](image-file-name.jpg)
```

Leave a blank line between paragraphs.

## Files you normally edit

- `index.md` — Home
- `about.md` — About
- `_posts/` — published posts
- `_drafts/` — unpublished templates/drafts

You do not normally need to edit `_layouts`, `_includes` or `_config.yml`.
