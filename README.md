# QB Models

Static site for qbmodels.com. Plain HTML + site.css, no build step.
The site is the catalog of fine-tuned models, recipes and evals.
All entries are in development.

- Preview: python3 -m http.server 8790 --bind 127.0.0.1
- Domain: see CNAME
- Sister links: relative (../<site>/index.html) for local review.
  To link by domain, set window.SISTER_ABSOLUTE=true in the script at the
  bottom of index.html.
- Drafts are reviewed as pull requests. Merge to the default branch publishes.
- Images are abstract illustrations from local renders.
