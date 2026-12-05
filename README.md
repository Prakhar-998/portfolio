# Portfolio

One-page portfolio of my production projects, plus a live demo of the
[AI Overview Citation Tracker](https://github.com/Prakhar-998/ai-overview-citation-tracker) dashboard.

- `index.html`: the page, plain HTML and CSS with no build step.
- `demo/ai-overview-citation-tracker/`: output of `python -m tracker report --sample` (fake data).
- Deployed on Vercel as a static site (`vercel.json`).

To refresh the demo, run `python -m tracker report --sample` in the tracker repo and copy
`dashboard/sample.html` to `demo/ai-overview-citation-tracker/index.html`.
