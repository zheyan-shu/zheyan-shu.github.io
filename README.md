# Zheyan Shu — academic homepage

A static website with separate pages for research, publications, notes, blog and CV. No server or account is required for hosting. The generated `dist/` directory can be deployed directly to any static host, including GitHub Pages.

## Local build

Install Python 3 and Pandoc. Run `python3 build.py` from this folder; then run `python3 -m http.server 8000 --directory dist` and open `http://localhost:8000`.

## Add a blog entry

Create `content/blog/YYYY-MM-DD-short-title.md`. Start with `# Your title`, then write the post in Markdown. Use `$...$` and `$$...$$` for mathematics. Re-run `python3 build.py`. Posts are listed newest first. No sample posts are published.

## Update notes

Edit the Markdown source in `content/notes/`. Downloadable PDFs and TeX sources with the same basename are copied automatically. The metadata and page structure are defined in `build.py`; visual styles are in `dist/style.css`.

## GitHub Pages

Publish the contents of `dist/` (not the containing folder) to the Pages publishing branch or upload it as the Pages build artifact. The site uses relative links, so it works under repository subpaths as well as a custom domain.

The publication entry and CV use the supplied biographical information; add the full verified bibliography and CV PDF when available.
# zheyan_web
