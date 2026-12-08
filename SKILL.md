---
name: workspace-archiving
description: Archive a cluttered agent workspace into per-task folders. Recover session titles and opening prompts from the local DSH session store, attribute stray files to their owning tasks, preserve data and deliverables, rescue results stranded in temporary directories, and back up obsolete scaffolding before cleanup. Use for 整理工作区、按任务归档、archive or tidy a workspace, and accumulated scratch-file clutter.
whenToUse: The user asks to organize, archive, or clean up a workspace by task or session, or to reduce root-level clutter.
---

# Workspace Archiving

Organize a workspace into a small set of per-task folders. Confirm which task owns each file
and what must be preserved before moving anything. Filenames alone are insufficient evidence.

## Rules

1. **Back up before removing anything.** Preserve files scheduled for removal under an agreed
   backup directory inside the intended workspace. Record their original relative paths.
2. **Use session evidence.** Read relevant local session titles, opening requests and file references.
   Do not infer a task or final folder name solely from a filename.
3. **Preserve raw data and deliverables.** Treat unclear files as retained. If the user identifies a
   directory as important, preserve all its contents unless explicitly instructed otherwise.
4. **Do not remove unreadable directories.** An access-denied subtree can contain unique results.
5. **Present the concrete mapping and removal list before execution.** Obtain confirmation unless
   the current user instructions already explicitly authorize that same concrete scope.
6. **Keep session records intact.** This skill organizes workspace files; it does not delete chat
   history, memory stores or credentials.
7. **Keep private evidence local.** Do not upload session records, prompts, filenames, extracted
   contents or credentials as part of archiving or publishing this skill.

## 1. Survey the intended workspace

Confirm the absolute workspace path. Inventory files, sizes, modified times and directory counts.
Respect repository instructions and ignore patterns. Identify active applications or processes
that may be writing to the workspace.

```powershell
Get-ChildItem -LiteralPath $workspacePath -Force |
  Select-Object Mode, LastWriteTime, Length, Name
```

Use `rg --files` for fast file discovery when available. Report unreadable directories rather than
silently treating them as empty. Separate ongoing work from completed tasks.

## 2. Recover tasks from the local DSH session store

Resolve DSH's home from the user's configuration. Default location:

```powershell
$dshBase = if ($env:DSH_HOME) { $env:DSH_HOME } else { Join-Path $env:USERPROFILE '.dsh' }
$sessionDir = Join-Path $dshBase 'storages\session_projcache\sessions'
Get-ChildItem -LiteralPath $sessionDir -Filter '*.json' | ForEach-Object {
  try {
    $record = Get-Content -LiteralPath $_.FullName -Raw -Encoding UTF8 | ConvertFrom-Json
    [pscustomobject]@{
      Id = $_.BaseName
      Title = $record.record.rows.title.val
      First = $record.record.rows.titleInput.val.first.text
      Modified = $_.LastWriteTime
    }
  } catch {
    Write-Warning "Cannot read session metadata: $($_.Exception.GetType().Name)"
  }
}
```

`title.val` normally holds the title. `titleInput.val.first.text` can recover a truncated opening
request. Worker-session prompts can establish parent-task relationships. Do not spawn workers
just because worker records exist.

Inspect the local `storages/workspace.json` mapping when necessary. Store schemas may differ by
DSH version: if fields or files are missing, stop guessing and describe the missing evidence.
Read the smallest relevant subset rather than dumping the entire history.

## 3. Attribute ambiguous files

Search the session cache for an exact deliverable filename, then read relevant surrounding context.
Multiple matching sessions can be false positives, references to earlier work, or real shared inputs.

```powershell
Get-ChildItem -LiteralPath $sessionDir -Filter '*.json' |
  Select-String -SimpleMatch -Pattern 'example_result.csv' -List |
  Select-Object Path
```

Use task instructions, recorded output paths, timestamps and dependencies together. Keep a separate
list of uncertain attributions. Never force a mapping merely to make the workspace look tidy.

## 4. Present a reviewable plan

Show `current path → owning task → destination → retained deliverables`, marking each attribution
as confirmed or uncertain. Name destination folders after deliverables when possible, otherwise
after the session's task title. Avoid exposing unrelated private task titles in examples or public docs.

Account for these cases:

- Pure question-and-answer tasks may have no files; do not create empty folders.
- Missing inputs or unfinished work may have no deliverables; record this accurately.
- Shared inputs should remain accessible to every dependent task.
- Merge related tasks only when authorized by the user.
- Keep scripts referenced by a README or needed to reproduce a result.

List proposed removals separately. Explain backup and restore locations, then obtain any confirmation
required by the current scope before executing the plan.

## 5. Back up and archive

Create a uniquely named backup directory. Preserve relative paths to avoid collisions between files
with the same name. Verify copies by size and, for important artifacts, by cryptographic hash.

Before each recursive move or delete, resolve absolute source and destination paths and verify they
remain inside the intended workspace or an explicitly approved backup location. Reject unexpected
path traversal or junctions. Use PowerShell cmdlets with `-LiteralPath` end to end.

Build operations from verified file objects, not shell command strings. Avoid piping `FileInfo`
objects through `switch -Regex`, which can stringify them and lose `.FullName`. Do not overwrite
existing destinations silently; compare, merge carefully or record a conflict.

After moving each task, re-list the destination and verify expected deliverables. A successful
command exit alone is not proof that the intended files moved.

## 6. Remove only verified obsolete scaffolding

Candidates include `__pycache__`, one-time probes and scratch iterations whose important results
and evidence are already retained. Preserve pipeline scripts, unique extracted data, original inputs,
non-reproducible assets and anything of uncertain value.

Move bulk scraped intermediate material to backup when it is the only evidence behind a result.
Never delete raw data solely because it is large. Follow the user's retention instructions.

If a move or deletion is denied, first determine whether the sandbox or a live process caused it.
Use the host's approval mechanism for a justified retry if needed. Do not bypass controls with
another shell, change ownership or alter ACLs without evidence of an actual permission issue and
the necessary authorization. Keep unresolved items in the final report.

## 7. Rescue temporary results

Inspect temporary directories before clearing them. They may hold final results written by a tool
or worker. Compare apparently duplicated files using hashes and timestamps; a matching filename
does not establish identical content.

Copy unique or newer results into the correct task folder and verify the copy before removing the
temporary original. Skip locked or unreadable areas and report them.

## 8. Verify and report

Verify key deliverables exist, retain expected sizes, and still open or pass their ordinary validation.
Check for accidental nesting such as `task/task/` and broken relative references. If a task's entry
script or README depends on the old layout, update the references or retain a compatible layout.

Write a local dated archive note containing:

- confirmed source-to-destination mapping;
- retained data, deliverables and reproduction scripts;
- backed-up or removed scaffolding;
- rescued temporary results;
- uncertain, unreadable or still-active items;
- backup location and restoration instructions.

Do not claim completion for blocked operations. Keep the note and any extracted session evidence
inside the user's local workspace; do not publish them with this reusable skill.
