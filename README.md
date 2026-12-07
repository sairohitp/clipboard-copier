## Clipboard Copier

Copy text to the clipboard with one click, with styles written in SCSS and compiled to CSS.

- Live app: https://sairohitp.github.io/clipboard-copier/
- Project page: https://sairohitp.github.io/clipboard-copier/project/
- All projects: https://sairohitp.github.io/portfolio/

### Features

- Select and copy text in one click
- Copied confirmation
- Styles written in SCSS

### Tech stack

HTML, SCSS and vanilla JavaScript.

### Run locally

| Task | Command |
|---|---|
| Open the app | `python3 -m http.server 8000`, then visit http://localhost:8000 |
| Build the project page | `make site` |
| Preview the project page | `make serve`, then visit http://localhost:8000 |
| Run the tests | `make test` |
| Run in Docker | `make docker`, then visit http://localhost:8080 |

### Project structure

| Path | Contents |
|---|---|
| `index.html` | App entry page |
| `index.js` | File |
| `package-lock.json` | File |
| `package.json` | npm scripts and dependencies |
| `styles` | Folder |
