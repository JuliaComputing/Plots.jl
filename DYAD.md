# Plots for the Dyad distribution

This branch is `Plots` v1.41.10 as the Dyad distribution ships it. It
differs from the upstream release in two ways:

- `plotly` is the only backend loaded by default, and it can export
  static images.
- The dependencies that bring restrictively licensed binaries into the
  distribution are optional, not required.

Each difference is its own commit. The commit message says what it
changes, why, how a user gets the feature back, and how to redo the
change on a newer upstream release.

Its version is `1.41.10+dyad.1`. The build metadata tells it apart from
upstream's 1.41.10 while still satisfying exact `= 1.41.10` compat
bounds.

## Patches

| Commit subject | What changes for users | Dependencies it changes |
| --- | --- | --- |
| default to the `plotly` backend | `using Plots` selects `plotly`, not GR | — |
| load the Plotly integration eagerly, with static export | `plotly` needs no runtime loading, and exports PNG, PDF and SVG through PlotlyKaleido | adds `PlotlyBase`, `PlotlyKaleido` and `Kaleido_jll` (headless Chromium) |
| make GR an optional backend | `gr()` needs `Pkg.add("GR")` | removes `GR`, `GR_jll`, Qt6, the X11 and input stack, GLFW, Cairo |
| make FFMPEG a weak dependency | encoding animations needs `Pkg.add("FFMPEG")` and `using FFMPEG` | removes `FFMPEG`, `FFMPEG_jll`, x264, x265, libfdk-aac |
| make Latexify an optional dependency | `pgfplotsx()` needs `Pkg.add("Latexify")` | removes `Latexify`, `Ghostscript_jll` |
| set the version to `1.41.10+dyad.1` | — | — |

Removing GR and FFMPEG only helps together: `GR_jll` itself depends on
`FFMPEG_jll`.

## Checking the branch

`Plots/test/dyad` is a small test environment without GR, FFMPEG or
Latexify. It checks the behavior listed above:

```sh
julia --project=Plots/test/dyad -e 'include("Plots/test/dyad/runtests.jl")'
```

The upstream test suite in `Plots/test` still installs GR, FFMPEG and
Latexify. Neither it nor the documentation in `docs`, which calls
`gr()`, builds animations and still calls GR the default, is kept
working on this branch.

## Moving to a newer upstream release

1. Rebase the patch commits onto the new upstream `Plots-v1.x.y` tag.
2. Where a commit conflicts, redo it by hand from the "Redo on rebase"
   steps in its message.
3. Run `Plots/test/dyad`.
4. Point the distribution at the rebased branch and check its license
   report: none of the packages the table lists as removed should be
   back.
