# Research diagrams

Sources for the diagrams on the research project pages, written in
[D2](https://d2lang.com). Jekyll ignores this folder; only the rendered SVGs
under `assets/img/research/` are published.

## Build

```bash
bin/diagrams
```

This renders every `_diagrams/<project>/<name>.d2` twice, to
`assets/img/research/<project>/<name>-light.svg` and `<name>-dark.svg`.
Commit the SVGs along with the sources: the deploy workflow does not run D2.

## Layout

- `lib/light.d2`, `lib/dark.d2`: the two palettes. They mirror the site colors
  in `_sass/_variables.scss` and `_sass/_themes.scss`; update them together.
- `lib/classes.d2`: the shared visual vocabulary. Diagrams use these classes
  and never set colors directly.
- `<project>/*.d2`: one file per diagram.

A diagram file does not compile on its own. The build script prepends a
palette and the classes, which is how one source yields both themes.

## Vocabulary

| Class                                                                  | Meaning                                                  |
| ---------------------------------------------------------------------- | -------------------------------------------------------- |
| `node`, `file`, `cell`                                                 | neutral program elements, artifacts, memory              |
| `defense`                                                              | what the system adds, and good outcomes (blue)           |
| `attack`                                                               | attacker-controlled data, actions and bad outcomes (red) |
| `secret`                                                               | sensitive data (gold)                                    |
| `group`, `panel`, `region`                                             | boundaries and frames                                    |
| `flow`, `flow-optional`, `flow-defense`, `flow-attack`, `flow-blocked` | edges; labels sit on a page-colored box                  |

Keep each diagram under about 900 px wide at natural size so labels stay
readable in the page column, and avoid Markdown or code blocks inside shapes:
they export as embedded HTML, which some viewers do not render.
