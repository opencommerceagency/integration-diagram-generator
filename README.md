# Integration Matrix

A browser tool for data integration and connector workshops. List a client's applications, record which data moves between them, and turn the result into a chord diagram that shows where the heaviest integration work sits.

It runs entirely in the browser. There is no backend and no build step, and workshop data never leaves the consultant's machine unless they export it.

## Features

1. **Matrix**: rows are source applications and columns are destinations. Click an intersection to add the data entities that move from the source to the destination.
   - Each entity has a common **label** (e.g. `Order`), which fills in the entity name on both sides. You can change either name, e.g. `Order → Sales Order`.
   - If an application already uses another name for that label elsewhere in the workshop, that name is filled in for you.
   - You can also add field mappings (`source_field -> destination_field`, or paste two spreadsheet columns), a frequency and notes.
2. **Chord diagram**: built from the matrix. You can weight it by data entities, field mappings or connections. A ranking of the most integrated applications sits next to it. You can download the chart as SVG or PNG.
3. **All data flows**: a flat list you can filter, handy for reviewing the matrix with the client.
4. **PDF report**: **Export → PDF report** puts the matrix, the chord diagram and the full list of data flows in one A4 landscape PDF, one view per page. It uses the browser's print dialog: choose "Save as PDF" as the destination.

## Saving and sharing work

- Work is **saved automatically in the browser** (localStorage) and stays on that machine only.
- **Export → JSON** saves a workshop file you can share or keep. **Import…** (or dragging a `.json` file onto the page) loads it again.
- **Export → ArchiMate exchange (XML)** writes the [Open Group ArchiMate Model Exchange File Format](https://www.opengroup.org/open-group-archimate-model-exchange-file-format). Applications become `ApplicationComponent`s, entities become `DataObject`s and each data entity becomes a `Flow` relationship named after its label. Archi, BiZZdesign, Sparx EA and other EA tools can import it.

### File format

The industry has no standard format for integration matrices (also called N² charts or interface catalogues). The closest standard is ArchiMate's exchange format, but it is XML, it is about architecture, and it is clumsy to round-trip. So the native format is a small JSON file, documented in [`public/integration-matrix.schema.json`](public/integration-matrix.schema.json) (served at `/integration-matrix.schema.json`):

```json
{
  "format": "integration-matrix",
  "version": 1,
  "workshop": { "name": "…", "client": "…", "date": "2026-12-07", "notes": "" },
  "applications": [
    { "id": "shop", "name": "Shopify Plus", "category": "Commerce" },
    { "id": "erp", "name": "NetSuite", "category": "ERP" }
  ],
  "flows": [
    {
      "id": "f1", "source": "shop", "target": "erp",
      "label": "Order", "sourceEntity": "Order", "targetEntity": "Sales Order",
      "fieldMappings": [{ "source": "email", "target": "entity.email" }],
      "frequency": "Near real-time", "notes": ""
    }
  ]
}
```

### Generating the JSON with AI

[`public/skills/integration-matrix/SKILL.md`](public/skills/integration-matrix/SKILL.md) is an [Agent Skill](https://agentskills.io) that tells an AI assistant how to turn workshop notes, transcripts or interface spreadsheets into a file the tool can import. It is served with the app at `/skills/integration-matrix/SKILL.md` and linked in the footer.

- **Any chat assistant:** paste the skill's URL or contents into the conversation together with your notes, and ask for the integration matrix JSON.
- **Claude Code:** save it as `~/.claude/skills/integration-matrix/SKILL.md`, e.g. `curl -o ~/.claude/skills/integration-matrix/SKILL.md --create-dirs https://<your-deployment>/skills/integration-matrix/SKILL.md`.
- **Claude apps:** zip the `integration-matrix` folder and upload it under Settings → Capabilities → Skills.

## Running it

The app is the static folder [`public/`](public/). `index.html` holds all the HTML, CSS and JavaScript, next to the bundled fonts. You can:

- **Open `public/index.html` directly** from disk. This works offline, e.g. at a client site.
- **Run it locally in Docker.** This uses Caddy and serves `public/` read-only on localhost:

  ```sh
  docker compose up -d        # http://127.0.0.1:8490  (override with PORT=xxxx)
  ```

  To share a local instance with your team over Tailscale: `tailscale serve --bg --https=8490 http://127.0.0.1:8490`.
- **Deploy it on Vercel.** Import the repository; [`vercel.json`](vercel.json) serves `public/` with no build step and sets the security headers.

## Design

The look follows the Open Commerce corporate style. That means BDO Grotesk, monochrome ink on white, square containers, and a warm autumn palette for data that has been validated for colour-vision deficiency. Tokens and rules are in [`DESIGN.md`](DESIGN.md), in [Google's DESIGN.md format](https://github.com/google-labs-code/design.md).

Chord diagram notes:

- Ribbons take the source application's colour. Their arrowhead points at the destination.
- With up to 8 applications, each application gets its own colour. With more than 8, colours follow the application **category** and a legend appears. Applications without a category, and any categories past the eighth, show as grey.
- Applications with no flows are left out of the chart. They still appear in the ranking table with zero.

## Contributing

Issues and pull requests are welcome at <https://github.com/opencommerceagency/integration-diagram-generator>. Please keep the app dependency-free and in a single `index.html`, and check both light and dark mode.

## License

The code is licensed under the [Apache License 2.0](LICENSE).

**Attribution is required.** If you redistribute Integration Matrix, modified or not, the Apache License requires you to keep the copyright notices, include the [LICENSE](LICENSE) and pass on the attribution notices in [NOTICE](NOTICE), which credit Open Commerce (sections 4a, 4c and 4d). Modified files must say that you changed them (section 4b).

The bundled BDO Grotesk font is © 2017 Lokal Container. It is licensed under the [SIL Open Font License 1.1](public/fonts/OFL.txt).

### Trademarks

"Open Commerce" and the Open Commerce logo are trademarks of Open Commerce. Forks and hosted copies may keep the **"By Open Commerce"** credit in the app header, unaltered and linking to opencommerce.agency, as long as they don't suggest that Open Commerce endorses their changes. Any other use needs permission. See [TRADEMARKS.md](TRADEMARKS.md) for the details.
