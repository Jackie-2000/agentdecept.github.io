# AgentDecept project page

Source for the AgentDecept project website: <https://jackie-2000.github.io/agentdecept.github.io/>

Static HTML, CSS and JavaScript with no build step and no external dependencies.

| File | Contents |
|---|---|
| `index.html` | Page content, links and citation |
| `style.css` | Styles and responsive layout |
| `app.js` | Report-vs-execution player, trajectory walkthrough, pressure explorer, auditor quiz, results chart, probe threshold switch |
| `assets/` | Paper figures and favicon |

Preview locally:

```sh
python3 -m http.server 8000
```

then open <http://localhost:8000/>.

Paper: <https://arxiv.org/abs/2610.39377> · Code: <https://github.com/UCSB-AI/AgentDecept>
