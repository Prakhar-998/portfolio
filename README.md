# Portfolio

Portfolio of my projects, plus a live demo of the
[AI Overview Citation Tracker](https://github.com/Prakhar-998/ai-overview-citation-tracker) dashboard and the results of
[workflow-agent-env](https://github.com/Prakhar-998/workflow-agent-env).

- `index.html`: the home page, plain HTML and CSS with no build step and no JavaScript.
- `projects/<name>/`: one page per project with the full problem, what I built and the result.
- `assets/site.css`: the shared stylesheet. Light theme, one raspberry accent. All motion is CSS: entrances,
  and a scroll-driven hero scene where the browser supports scroll timelines. Without that support, or with
  reduced motion, the page shows its finished state.
- `assets/fonts/`: Archivo (variable, SIL Open Font License), self-hosted.
- The hero tiles in `index.html` are the 45 Gemini episodes from `workflow-agent-env/runs/gemini.jsonl`
  (task, seed, reward, broken rules), one tile per episode.
- `assets/img/`: card images. Light-mode screenshots of the live dashboard and the
  results page (PNG), the GSC Streamlit demo (WebP), and architecture diagrams for the code-only projects (SVG).
- `resume.pdf`: my resume, linked from the header.
- `demo/ai-overview-citation-tracker/`: output of `python -m tracker report --sample` (fake data).
- `demo/workflow-agent-env/`: output of `python -m workflow_env report` (real model runs on simulated data).
- Deployed on Netlify as a static site (`netlify.toml`): https://prakhar-jaiswal.netlify.app

To refresh the demo, run `python -m tracker report --sample` in the tracker repo and copy
`dashboard/sample.html` to `demo/ai-overview-citation-tracker/index.html`.
