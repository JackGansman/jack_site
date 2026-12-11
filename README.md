# jackgansman.com

Personal site, built by GitHub Pages (Jekyll) from the `main` branch.

## Publishing a paper

1. Open the `_papers` folder on GitHub and click **Add file → Create new file**.
2. Name it with dashes and `.md` at the end, e.g. `my-first-paper.md`. The name becomes the web address: jackgansman.com/papers/my-first-paper/
3. Paste the top block from `example-paper.md` (the lines between the two `---`), fill in the title, date and summary, and leave out `published: false`.
4. Write the paper below the second `---`. Leave a blank line between paragraphs; `## ` starts a section heading.
5. Click **Commit changes**. The site rebuilds in about a minute, and a Papers link appears in the menu.

Optional PDF: upload the file to `papers/files/` (Add file → Upload files), then add `pdf: /papers/files/your-file.pdf` to the paper's top block.
