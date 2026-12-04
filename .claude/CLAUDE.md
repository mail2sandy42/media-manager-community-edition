# Rules for every 99technest project

- **GitHub Actions start by hand, never by themselves** (set 2026-11-19; the owner: "All github actions must be a
  manual trigger. Nothing should be automatic."). Every workflow in `.github/workflows/` has `workflow_dispatch`
  alone: never add a `push`, `pull_request`, `schedule` or other automatic trigger. The owner starts runs when they
  want them: never start one yourself unless the owner asks for that run.
- **Product films and their materials live in `product-demos`** (set 2026-12-04). The local folder is
  `D:\Programming\99technest\product-demos`; the git repo is https://github.com/mail2sandy42/product-demos (private,
  `main`). It holds the scripts, notes, captions and credit lines of every product's demo and commercial, one folder per
  product, and the cast kit in `materials/` (Maya, Tara and Arjun, their voices and the 3D cast). Read its `README.md`
  and `materials/README.md` before making any film. A product with no film yet starts from there too. Whoever changes
  anything there commits it to `main` and pushes it, unasked. Films and audio exports stay out of git (its
  `.gitignore`); never commit a wireframe or a secret there. Only the session `Video support (always on)` puts a film
  on the website.
