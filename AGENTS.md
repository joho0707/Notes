# Notes Repository Instructions

`Notes/` is a standalone Git repository containing Markdown study notes for TU856/1 modules (`Communications`, `IT Fundamentals`, `Mathematics 1`, `Program Design`, `Programming`, `Web Development`) plus `TODO.md`.

## Formatting & Style

- Use clear Markdown hierarchy: one `# Title` per file, followed by `##` and `###` sections.
- Format key definitions consistently as `- **Term** - concise explanation`.
- Always specify a language tag on fenced code blocks (e.g., ```` ```c ````, ```` ```python ````, ```` ```html ````).
- Use KaTeX/LaTeX delimiters (`$...$` inline, `$$...$$` display on its own line) for mathematical formulas in `Mathematics 1` and `Program Design`.
- Keep `markdown.validate.enabled` compatibility in mind: avoid broken relative links or malformed headings.

## Editing Guidelines

- Preserve existing notes and personal phrasing when expanding incomplete sections or adding examples.
- When completing a topic tracked in `TODO.md`, check with the user before marking items done unless explicitly asked to update `TODO.md`.
