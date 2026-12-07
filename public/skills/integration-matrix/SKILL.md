---
name: integration-matrix
description: Turn workshop notes, transcripts, architecture documents or interface spreadsheets into an Integration Matrix JSON file (format "integration-matrix", version 1) that the Integration Matrix tool can import. Use when someone asks to build, draft, extend or clean up an integration matrix, data flow inventory, interface catalogue or N² chart, or to prepare a file for the Integration Matrix tool's chord diagram.
---

# Integration Matrix JSON

The Integration Matrix is a browser tool for data integration workshops. It lists a client's applications, records which data moves from one application to another, and draws a chord diagram of the result. It imports a small JSON file. This skill explains how to write that file from whatever material you are given.

The JSON Schema is published next to the app at `/integration-matrix.schema.json`. Source code: <https://github.com/opencommerceagency/integration-diagram-generator>.

## Workflow

1. **Read all the material first.** Collect every application and every movement of data before writing anything.
2. **List the applications.** One entry per system, named the way the client names it (`NetSuite`, not `ERP system`). Give each a category.
3. **List the flows.** One flow per data entity per direction: "Shopify sends orders to NetSuite" is one flow. If NetSuite sends fulfilment status back, that is a second flow.
4. **Name each flow** with a label and the entity name on each side (see the rules below).
5. **Add details you actually have:** field mappings, frequency, notes. Leave them out when the material doesn't say.
6. **Check the result** against the checklist at the end, then output the JSON.

Don't invent applications, flows or fields. If something is implied but not stated, include it only if it is very likely, and say so in `notes` (`"Assumption: …"`). List open questions in `workshop.notes`.

## File structure

```json
{
  "format": "integration-matrix",
  "version": 1,
  "workshop": { "name": "", "client": "", "date": "YYYY-MM-DD", "notes": "" },
  "applications": [ { "id": "", "name": "", "category": "", "notes": "" } ],
  "flows": [
    {
      "id": "", "source": "", "target": "",
      "label": "", "sourceEntity": "", "targetEntity": "",
      "fieldMappings": [ { "source": "", "target": "" } ],
      "frequency": "", "notes": ""
    }
  ]
}
```

`format`, `version`, `applications` and `flows` are required. Use an empty string rather than `null` for anything you don't know. Don't add other keys; the tool ignores them.

## Rules

### Workshop

- `name`: a short title, e.g. `"Order-to-cash integrations"`.
- `client`: the client's name, if given.
- `date`: ISO date (`2026-12-07`) or empty.
- `notes`: scope, sources used, assumptions and open questions.

### Applications

- `id`: short, unique, lowercase slug, stable across edits: `shopify`, `netsuite`, `wms`. Flows refer to it.
- `name`: the product or the client's own name for it (`Shopify Plus`, `Warehouse WMS`).
- `category`: a short type such as `Commerce`, `ERP`, `PIM`, `CRM`, `Marketing`, `Support`, `Logistics`, `Payments`, `Data`, `Middleware`. Reuse the same spelling for the same kind of system.
- **Order matters.** It sets the row and column order of the matrix and the order around the chord diagram. Put systems of the same category next to each other, and start with the core systems (commerce, ERP).
- With more than 8 applications, the diagram is coloured by category. Keep to 8 categories or fewer; anything past the eighth turns grey.
- Include only applications that send or receive data, unless the client explicitly wants a system shown with no flows.

### Flows

- `id`: unique, e.g. `f1`, `f2`, ….
- `source` and `target`: application `id`s. They must exist and must differ. Data moves **from** source **to** target.
- `label` (required): the common business name for the data, e.g. `Order`, `Product`, `Customer`, `Stock level`, `Shipment`, `Invoice`, `Refund`. Use the same label every time the same concept appears, so the matrix stays readable. Use singular nouns in title case.
- `sourceEntity`: what the source application calls it. `targetEntity`: what the destination calls it. For Shopify → NetSuite orders that is `Order` → `Sales Order`. If you don't know a system's own term, repeat the label.
- Be consistent: if an application calls a `Customer` an `Account` in one flow, use `Account` for that application in every flow with the label `Customer`.
- One flow per entity. "Products, prices and stock go to the shop" is three flows (`Product`, `Price`, `Stock level`), unless the material clearly treats them as one feed.
- Middleware: by default, model flows between the systems that own and use the data, and name the middleware in `notes` (`"Via Celigo"`). Add the middleware as an application only when the client wants to see it in the diagram; then route the flows through it (source → middleware → target, two flows).
- `fieldMappings` (optional): only fields the material names. Each entry is `{ "source": "field in source", "target": "field in destination" }`. Leave one side empty when it is unknown or doesn't exist. Use the systems' own field names (`customer.email` → `email`).
- `frequency`: one of `Real-time`, `Near real-time`, `Scheduled batch`, `On demand`, `One-off migration`, or empty. Webhooks and event streams are `Real-time`; polling every few minutes is `Near real-time`; nightly or hourly jobs are `Scheduled batch`; a manual export is `On demand`. Put the exact schedule in `notes` (`"Nightly at 02:00"`).
- `notes`: anything else that matters: middleware, direction of truth, filters, known issues, assumptions.

## Example

Input: "Orders flow from Shopify into NetSuite in real time through Celigo. NetSuite pushes stock levels to Shopify every 15 minutes. Akeneo is the source of product data for the shop."

```json
{
  "format": "integration-matrix",
  "version": 1,
  "workshop": {
    "name": "Commerce integrations",
    "client": "",
    "date": "",
    "notes": "Open question: how are refunds synced back to NetSuite?"
  },
  "applications": [
    { "id": "shopify", "name": "Shopify Plus", "category": "Commerce" },
    { "id": "akeneo", "name": "Akeneo", "category": "PIM" },
    { "id": "netsuite", "name": "NetSuite", "category": "ERP" }
  ],
  "flows": [
    {
      "id": "f1", "source": "shopify", "target": "netsuite",
      "label": "Order", "sourceEntity": "Order", "targetEntity": "Sales Order",
      "fieldMappings": [], "frequency": "Real-time", "notes": "Via Celigo"
    },
    {
      "id": "f2", "source": "netsuite", "target": "shopify",
      "label": "Stock level", "sourceEntity": "Inventory Item", "targetEntity": "Inventory Level",
      "fieldMappings": [], "frequency": "Near real-time", "notes": "Every 15 minutes"
    },
    {
      "id": "f3", "source": "akeneo", "target": "shopify",
      "label": "Product", "sourceEntity": "Product", "targetEntity": "Product",
      "fieldMappings": [], "frequency": "", "notes": ""
    }
  ]
}
```

## Checklist before you output

- [ ] `"format": "integration-matrix"` and `"version": 1` are present.
- [ ] Every application `id` is unique, and every flow `id` is unique.
- [ ] Every flow's `source` and `target` is an existing application `id`, and they differ.
- [ ] Every flow has a non-empty `label`.
- [ ] The same concept uses the same label everywhere, and each application uses one entity name per label.
- [ ] `frequency` is one of the listed values or empty.
- [ ] Nothing is invented; assumptions are marked in `notes`.
- [ ] The output is valid JSON: double quotes, no comments, no trailing commas.

## Output

Return the JSON on its own, in a single `json` code block, or save it as a `.json` file (e.g. `acme-integration-matrix.json`) if you can write files. After it, list in a few lines any assumptions and open questions.

To use it, open the Integration Matrix tool and choose **Import…**, or drag the file onto the page. Import replaces the current workshop, so export the current one first if it matters.

To extend an existing workshop, take its exported JSON as the starting point. Keep the existing `id`s, append new applications and flows, and return the whole file.
