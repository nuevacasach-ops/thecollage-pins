# thecollage-pins

Public image hosting for Pinterest bulk upload (House of Sneakers DE / The Collage Company).

- One folder per publish day: `YYYY-MM-DD/pin<NN>_<clickref>.jpg`
- Images are referenced by the Pinterest bulk CSV via jsDelivr:
  `https://cdn.jsdelivr.net/gh/nuevacasach-ops/thecollage-pins@main/<day>/<file>.jpg`
- No website, no GitHub Pages, no build. Do not delete files of pins that are scheduled or live.
- Every image carries IPTC XMP `DigitalSourceType` (AI-modified disclosure).
