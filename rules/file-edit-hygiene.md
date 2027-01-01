# File Edit Hygiene: Preserve Encoding and Line Endings

## Purpose
An edit should only change the lines it means to change. On 2026-12-02 a scripted rewrite of
`~/.agents/obsidian-config.json` turned a one-line change into a whole-file diff: the file was
LF, and Python's text-mode `open(p, 'w')` on Windows wrote CRLF. A later "fix" guessed CRLF
from the surrounding repo and was wrong again. Whole-file churn hides the real change in
review, breaks `diff`, and can break shell scripts outright.

## The Rule
Before rewriting any existing file with a script (Python, PowerShell, sed, jq, `json.dump`):

1. **Detect, don't guess.** Read the file's actual bytes first: line ending (LF vs CRLF), BOM,
   and whether it ends with a trailing newline. The convention of neighbouring files is not
   evidence about this one.
2. **Write the same back.** Read and write in binary or with `newline=''`, and re-apply exactly
   what you detected. Never use text-mode `'w'` on Windows for an existing file. Prefer the
   Edit tool, which preserves endings, over scripted whole-file rewrites.
3. **Re-serialising formats (JSON, YAML) also counts.** `json.dump` changes indentation, key
   order, escaping, and the final newline. Match the original's indent, then restore its
   ending and trailing newline.
4. **Verify with a diff before reporting done.** Compare against the original (`git diff`, or a
   backup copy outside git). If the diff touches more lines than you meant to change, fix the
   bytes before moving on, and don't present it as "just line endings".
5. **Keep the backup until the diff is clean.** Files outside git (`~/.agents/`, vault notes)
   have no history, so copy them before editing and delete the copy only after step 4 passes.

## Scope
Applies to every file in every repo, the Obsidian vault, and `~/.agents/` itself. New files
follow the convention of their directory (or `.editorconfig` / `.gitattributes` if present).
