# Pradyumna-SV.github.io

Personal portfolio and writing site, published with GitHub Pages and Jekyll.

## Update portfolio content

Edit [`_data/content.yml`](_data/content.yml) to update the name, bio, profile links, resume URL, and contact details. Add your Google Scholar profile URL under `scholar` when it is ready; the homepage will show that link when the value is non-empty. The homepage template reads this file, so routine content updates do not require editing HTML. Keep YAML indentation consistent (two spaces); quote text containing YAML punctuation when needed.

## Publish a blog post

1. Create a Markdown file in `_posts/` named `YYYY-MM-DD-short-title.md` (for example, `2026-12-19-my-first-post.md`).
2. Add front matter at the top:

   ```yaml
   ---
   layout: post
   title: "My first post"
   excerpt: "A short summary shown in the Writing list."
   ---
   ```

3. Write the post below the closing `---` using Markdown and push the commit to the GitHub Pages branch. Jekyll builds the post and lists it in the homepage Writing section automatically. Posts dated in the future are not normally published until that date.

See [`_posts/README.md`](_posts/README.md) for the post template. `content.json` is the old content file and is no longer used by the site; `_data/content.yml` is now the source of truth.
