# Academic homepage

Requires Kodama: https://github.com/kodama-community/kodama/releases

Edit `trees/index.md`. Run `kodama serve` to preview, then `kodama build` to generate the `docs/` directory. For GitHub Pages, upload the project to a repository named `<username>.github.io`, commit the generated `docs/` directory, and select Settings > Pages > Deploy from a branch > main > /docs. Add an empty `docs/.nojekyll` file before committing.

All subtrees use `catalog="false"` to exclude them from the table of contents. This starter has not been built against the Kodama binary; if the version still renders an empty sidebar, hide its actual container in a custom theme after inspecting the rendered HTML. No specific AI counterexamples or contact email have been added because these have not been supplied. Verify the biographical wording before publishing.

## Add a counterexample PDF

Place the PDF in `assets/counterexamples/`, e.g. `assets/counterexamples/example-01.pdf`. Inside the AI-Assisted Counterexamples block in `trees/index.md`, add a Markdown list item:

```markdown
1. Title of the counterexample. [PDF](/assets/counterexamples/example-01.pdf)
```

The filename is illustrative: replace it and the title with your actual file and title. Run `kodama build` again, check `docs/assets/counterexamples/`, and commit the source and generated output. Do not publish unverified results as established counterexamples.
