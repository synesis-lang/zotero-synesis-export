# Synesis for Zotero

**Documentary evidence into Synesis: a Zotero 7 plugin.**

[Synesis](https://synesis-lang.org) is an open declarative language for knowledge produced by people or by AI: you declare your project's rules, and the compiler checks every representation against them and produces traceable structures for analysis, graphs and AI applications.

This plugin is where the sources come in. It exports the highlights and notes you made on PDFs in
Zotero as Synesis annotations (`.syn`), identified by the item's citation key and with your tags
as codes, so that the excerpts
you selected can be coded (by you, by [synesis-coder](https://github.com/synesis-lang/synesis-coder)
or by the [assistant](https://github.com/synesis-lang/synesis-skill)) and checked by the compiler
without losing the link to the document.

## Features

- Export highlighted text from PDFs
- Export user comments associated with highlights
- Export tags as codes
- Export selected items or entire library
- **Configurable field names** for compatibility with your project template
- Output in Synesis format (`.syn`) ready for qualitative analysis

## Installation

### Method 1: Install from XPI file

1. Download `synesis-export.xpi` from Releases
2. In Zotero, go to **Tools > Add-ons**
3. Click the gear icon and select **Install Add-on From File...**
4. Select the downloaded `.xpi` file
5. Restart Zotero

### Method 2: Build from source

1. Clone this repository
2. Run the build script:
   ```bash
   cd zotero-synesis-export
   zip -r synesis-export.xpi manifest.json bootstrap.js content/ update.json LICENSE
   ```
3. Install the generated `.xpi` file as described above

### Method 3: Use build batch command

Windows: powershell -File build.ps1
Linux/Mac: ./build.sh

## Usage

### Export Selected Items

1. Select one or more items in your Zotero library
2. Right-click and select **Export Annotations to Synesis...**
3. Choose a location to save the `.syn` file

### Export All Annotations

1. Go to **Tools > Export All Annotations to Synesis...**
2. Choose a location to save the `.syn` file

### Configure Field Names

1. Go to **Tools > Synesis Export Preferences...**
2. Enter custom field names for:
   - **Quotation** (highlighted text) - default: `QUOTATION`
   - **Memo** (user comments) - default: `MEMO`
   - **Code** (tags) - default: `CODE`
3. Click OK to save

This allows you to customize the output format for compatibility with your project template.

## Output Format

The plugin exports annotations in Synesis format:

```
SOURCE @authorYear
END SOURCE

ITEM @authorYear
    QUOTATION : The exact highlighted text from the PDF
    MEMO : User's comment associated with the highlight
    CODE : first_tag
    CODE : second_tag
END ITEM
```

### Field Descriptions

- **SOURCE**: One block per bibliographic item (identified by citekey)
- **ITEM**: One block per annotation
  - `QUOTATION`: The literal highlighted text (required)
  - `MEMO`: User's comment (optional, only if present)
  - `CODE`: Tags applied to the annotation (optional, one line per tag)

Note: Field names (QUOTATION, MEMO, CODE) can be customized via preferences.

## Requirements

- Zotero 7.0 or later
- PDF annotations created using Zotero's built-in PDF reader

## Compatibility

This plugin is designed for Zotero 7 only. It uses the new bootstrapped plugin architecture.

## Synesis ecosystem

| Module | Role | Repository |
|---|---|---|
| Compiler | Validates a project against its template and exports the knowledge | [synesis](https://github.com/synesis-lang/synesis) |
| Coder | Method-guided AI extraction; agents drive it over MCP | [synesis-coder](https://github.com/synesis-lang/synesis-coder) |
| Skill | The assistant: teaches the language and runs a project with you, in Claude or OpenCode | [synesis-skill](https://github.com/synesis-lang/synesis-skill) |
| Graph | Materializes the knowledge in graph databases for queries, metrics and AI agents | [synesis-graph](https://github.com/synesis-lang/synesis-graph) |
| Explorer | VS Code extension: editing, validation, conceptual navigation, relation views | [synesis-vscode](https://github.com/synesis-lang/synesis-vscode) |
| LSP | Language server: the compiler's diagnostics in any editor | [synesis-lsp](https://github.com/synesis-lang/synesis-lsp) |
| Help | Offline language reference for people and agents | [synesis-help](https://github.com/synesis-lang/synesis-help) |
| **Zotero** ← you are here | Sources, highlights and notes enter the project | [zotero-synesis-export](https://github.com/synesis-lang/zotero-synesis-export) |

Website: [synesis-lang.org](https://synesis-lang.org) · Documentation: [English](https://synesis-lang.org/en/) · [Português](https://synesis-lang.org/pt/) · Examples: [case-studies](https://github.com/synesis-lang/case-studies)

---

## License

MIT License - see [LICENSE](LICENSE) for details.

## Author

Christian M. De Britto

## Related

- [Synesis Language](https://github.com/synesis-lang/synesis)
- [Zotero](https://www.zotero.org/)
