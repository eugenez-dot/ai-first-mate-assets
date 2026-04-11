# ai-first-mate-assets

Public asset store for [ai-first-mate](https://github.com/eugenez-dot/ai-first-mate).

Files here are served via `raw.githubusercontent.com` so they can be embedded in
external systems (Linear comments, dashboards, etc.) — which the main repo
cannot do because it is private.

## Nyan cat status GIFs

Used by the middleware to animate agent-phase comments in Linear.

| State | URL |
|-------|-----|
| running | https://raw.githubusercontent.com/eugenez-dot/ai-first-mate-assets/main/nyan-running.gif |
| success | https://raw.githubusercontent.com/eugenez-dot/ai-first-mate-assets/main/nyan-success.gif |
| halted  | https://raw.githubusercontent.com/eugenez-dot/ai-first-mate-assets/main/nyan-halted.gif |

Source pipeline (Pillow) lives in the main repo at `assets/build_nyan_gifs.py`.
To regenerate: run the builder there and copy the outputs here.
