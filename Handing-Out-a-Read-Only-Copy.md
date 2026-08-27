# Handing Out a Read-Only Copy

A working file hands the recipient the keys to it — the same Save button, the same wizard, the same
edit drawer. A finished tool usually has to be passed on to a steering committee, an external
auditor or a client, and what reaches them is not the working file in disguise. The sidebar's
exchange group carries an **Export a read-only copy** action for that.

## What the action does

One click writes a second HTML file next to the working one. The two files share everything that
makes the tool useful — same schema, same records, same dashboard tiles, same settings — and
disagree on a single flag:

- **The copy carries `settings.readOnly: true`.** The whole UI watches the flag and renders the
  read-only variant: the Settings page is gone, the New button is hidden, undo and redo disappear,
  bulk select is disabled, row click no longer opens the edit drawer, the Wizard and the AI
  proposals are absent, and Import and Merge are not reachable. Reference chips still resolve, but
  only by switching to the referenced entity — opening a record there would be a write surface.
- **The filename is `<fileStem>-report-<YYYY-MM-DD>.html`.** A quick search for `report-` in the
  folder lands only on copies, so they are not confused with the working file. The export uses the
  same date helper as a normal save, so the two stay consistent.
- **A banner sits above the file bar** with the export label, the version carried from
  `settings.version` and the export timestamp. The banner is the signal: a recipient who sees it
  knows the file cannot be saved, before they try.

![The exported copy with its read-only banner](https://raw.githubusercontent.com/m-dohmen/openToolbox/main/docs/screenshots/report-banner.png)

The action lives in the same sidebar group as *Export CSV* and *Export JSON*. The rest of the
sidebar stays where it always was — it is a hand-out, not an edit path.

## What changes on the source

The source's change log gets an entry — `"Berichtskopie exportiert"` in German, `"Read-only report
copy exported"` in English — at the moment the action is clicked. The entry is added to the
in-memory log immediately and lands on disk the next time the source is saved; without it nobody
can later tell which report came from which revision. Saving the source afterwards is what makes the
entry permanent.

## How it builds

The same single-file build path produces both source and copy. The export is a plain
`buildDocument(reportPayload)` over a payload where the write flags (`auditLog`, `ai.enabled`,
`mode`) are forced to a safe default. There is no second bundle, no separate Vite entry, and no
runtime difference beyond the flag itself — which is what makes the read-only copy honest: there is
no second code path that could disagree with the source's contract.

See [`AGENTS.md`](https://github.com/m-dohmen/openToolbox/blob/main/AGENTS.md) for the build-side
details and the smoke tests covering the action.

## What it is not

The copy is **not encryption**, and it is **not the [settings lock](Security-and-Encryption#locking-the-settings-against-accidental-change)**. The point of the read-only copy is to give a
recipient something they can read and pass on without being tempted or able to edit it; the
encryption is what keeps a file's contents from being read at all, and the settings lock is what
keeps the working file from being reconfigured mid-use. They address different threats and stay
separate.

The copy is also **not a snapshot** — both files read the same date and the same change log. If the
working file is edited and saved after a copy has been exported, the two diverge on disk; the copy
remains what was exported at click time, the working file holds whatever the user has changed
since. That is the intended shape: one source of truth, one hand-out per revision.
