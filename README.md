# Portfolio

One-page portfolio of my projects, plus a live demo of the
[AI Overview Citation Tracker](https://github.com/Prakhar-998/ai-overview-citation-tracker) dashboard and the results of
[workflow-agent-env](https://github.com/Prakhar-998/workflow-agent-env).

- `index.html`: the page, plain HTML and CSS with no build step.
- `resume.pdf`: my resume, linked from the header.
- `demo/ai-overview-citation-tracker/`: output of `python -m tracker report --sample` (fake data).
- `demo/workflow-agent-env/`: output of `python -m workflow_env report` (real model runs on simulated data).
- Deployed on Netlify as a static site (`netlify.toml`): https://prakhar-jaiswal.netlify.app

To refresh the demo, run `python -m tracker report --sample` in the tracker repo and copy
`dashboard/sample.html` to `demo/ai-overview-citation-tracker/index.html`.
