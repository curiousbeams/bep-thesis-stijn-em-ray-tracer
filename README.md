# EM Ray Tracer: bachelor thesis

The bachelor thesis of Stijn Kempen (Applied Physics, TU Delft, Curious Beams Lab), written as
a MyST site: *EM Ray Tracer, a Differentiable Framework for Simulation, Aberration Analysis and
Optimization of Electron-Optical Systems*. The package itself lives at
[curiousbeams/em-ray-tracer](https://github.com/curiousbeams/em-ray-tracer).

## Running it locally

```bash
uv sync
uv run myst start
```

The interactive figures need a kernel. For live widgets locally, start a Jupyter server in
this folder,

```bash
uv run jupyter lab --no-browser --IdentityProvider.token=thesis \
  --ServerApp.allow_origin='http://localhost:3000'
```

and swap `jupyter: true` for the commented `jupyter.server` block in `myst.yml` before
`myst start`. Without it, `jupyter: true` falls back to mybinder.org, which is slow to build
this image. On Curvenote, the `Dockerfile` and `requirements.txt` build the kernel's image
instead.

## Deploying

The site is part of the curious-beams venue on Curvenote, in the `theses` collection.

- **Pull requests to `main`** build a preview draft and comment its link on the PR
  (`.github/workflows/draft.yml`).
- **Pushes to `main`** submit a new version of the site (`.github/workflows/submit.yml`).

Both use the curiousbeams organization's `CURVENOTE_TOKEN` secret, so they only run for
branches in this repository, not for pull requests from forks. To submit by hand instead:

```bash
curvenote submit curious-beams --kind thesis --collection theses
```

The thesis was first written in
[stjkempen/thesis-em-ray-tracer](https://github.com/stjkempen/thesis-em-ray-tracer), whose
history this repository carries on.

## Layout

- `index.md`: the title page. `01_intro.md` to `08_conclusion.md`: the chapters, each with
  its own figure and equation numbering (`4.1`, `4.2`, …). `appendix/`: the appendices.
- `notebooks/`: one notebook per widget, the cell labelled `app:<name>` and embedded by the
  results chapter with `:::{figure} #app:<name>`. `playground.py` holds the plotting and
  widget helpers.
- `figures/`: the thesis figures, each widget's opening state as a static placeholder
  (`<name>_placeholder.png`), the cover (also the thumbnail), and the logos.
  `uv run python scripts/make_placeholders.py` regenerates the placeholders by running every
  notebook, and saves each notebook with the output of its `app:` cell, which the pages embed.
  Without that output a page shows neither the widget nor its placeholder, so rerun the script
  after editing a notebook.

## Dependencies

em-ray-tracer is installed from a commit tarball of its `main` branch, pinned in
`pyproject.toml`, so the kernel image needs no git. Torch comes from the CPU wheel index,
which keeps the image free of the CUDA libraries. The writing tools (mystmd, jupytext) are in
the `dev` group and stay out of the image.

After changing `pyproject.toml`:

```bash
uv lock
uv export --no-dev --emit-index-url --output-file requirements.txt
```
