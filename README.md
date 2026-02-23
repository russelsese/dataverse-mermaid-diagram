# Dataverse to Mermaid ER Diagram

A single-file browser tool that converts a Microsoft Dataverse JSON schema export into a **Mermaid ER diagram** — no server, no build step, no dependencies to install.

## Live Demo

**[Try it now](https://russelsese.github.io/dataverse-mermaid-diagram/)**

## Features

- Drag-and-drop or click-to-browse JSON file upload
- Parses Dataverse entity relationships (one-to-many, many-to-one, many-to-many)
- Generates Mermaid `erDiagram` code with line numbers
- Live diagram preview rendered in the browser
- Copy Mermaid code to clipboard
- Copy diagram as PNG
- Download diagram as SVG
- Three built-in sample JSON files to download and try

## Sample Files

| File | Description |
|------|-------------|
| `sample-10-entities-school.json` | 10-entity school schema (students, courses, grades, etc.) |
| `sample-20-entities-hospital.json` | 20-entity hospital schema (patients, doctors, admissions, etc.) |
| `sample-50-entities-manufacturing.json` | 50-entity manufacturing schema (production orders, machines, inventory, etc.) |

## How to Use

1. Open `index.html` directly in any modern browser (no server needed)
2. Either:
   - **Upload your own file** — drag and drop or click the upload box to browse for a Dataverse JSON schema export
   - **Try a sample** — click one of the sample file links below the upload box to download a pre-built JSON file, then upload it
3. View the parsed JSON, the generated Mermaid code, and the live diagram preview
4. Use the action buttons to copy or download the diagram

## Expected JSON Format

The tool expects a Dataverse metadata export in this shape:

```json
{
  "value": [
    {
      "LogicalName": "account",
      "SchemaName": "Account",
      "OneToManyRelationships": [ { "ReferencingEntity": "contact" } ],
      "ManyToOneRelationships": [ { "ReferencingEntity": "account", "ReferencedEntity": "systemuser" } ],
      "ManyToManyRelationships": [ { "IntersectEntityName": "accountleads" } ]
    }
  ]
}
```

## Output

The tool generates a `erDiagram` block compatible with [Mermaid](https://mermaid.js.org/), which can be pasted directly into:

- GitHub Markdown
- Mermaid Live Editor
- Notion, Confluence, or any tool with Mermaid support
