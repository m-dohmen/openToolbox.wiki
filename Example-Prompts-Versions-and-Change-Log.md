# Example Prompts, Versions and the Change Log

Three small features that only matter once a file leaves the machine it was built on — which, for
this kind of tool, is immediately.

## Example prompts: the file explains itself

The awkward moment with a generated tool is the one after handover. Somebody wants a column added,
and the only people who know it is a five-word change are the person who built it and the agent
that wrote it.

So the built file says so itself. At each place worth changing — the header, the table, the sidebar
filters, the dashboard, the edit form, the CSV import, the AI dock, the settings page — a box in the
attention colour states what generates that part, and offers a ready-made prompt with a copy button.

![Example prompt boxes in the list view](https://raw.githubusercontent.com/m-dohmen/openToolbox/main/docs/screenshots/example-prompts.png)

For example, above the table:

> Which columns you see, in which order, and which fields exist at all comes from SCHEMA in
> `src/domain.js`.
>
> **Example prompt** — *"Add a 'Priority' field with the values high, medium and low, show it as a
> column after the owner, and make it filterable in the sidebar."*

The recipient copies that, hands it to whichever agent they use, and gets the change. They never
needed to know this wiki exists.

### It ships on, and you should usually turn it off

`examplePrompts` defaults to **true**, because the template's job is to teach — someone opening the
demo or a first build should discover how it works without being told.

A finished tool for a client is the opposite situation: there the boxes are noise and a distraction
from the actual data. **Switch them off before handover.** One toggle in Settings → Appearance, or
`examplePrompts: false` in `DEFAULT_SETTINGS` to ship them off from the start. `AGENTS.md` tells
agents to make that call rather than leaving it to the recipient.

While you're at that handover step, the same reasoning applies to the settings page itself: if the
recipient only enters data, lock it — Settings → Security → *Protect settings*, described under
[Security and Encryption](Security-and-Encryption#locking-the-settings-against-accidental-change).

## Version numbers

Free text in Settings → Application: `1.4`, `2026-Q3`, `final for steering committee`. Whatever the
engagement actually calls its versions.

Two places it shows up:

- **As a badge next to the title**, so anyone looking at the open file knows which one they have.
- **In the saved file name** — `project-portfolio-2.1-2026-08-15.html`. This is the one that earns
  its keep: in a mail thread with four attachments, the right file is identifiable without opening
  any of them.

Empty by default, and then neither the badge nor the file-name segment appears — existing tools are
unaffected.

## The change log

One entry per save: timestamp, version, and a note. With the log on, saving asks first:

![The save dialog asking what changed](https://raw.githubusercontent.com/m-dohmen/openToolbox/main/docs/screenshots/save-dialog.png)

That extra step is the feature, not a side effect. A log that is filled only when somebody
remembers to open a log view stays empty, and an empty audit trail is worse than none — it looks
like nothing happened.

The **Change log** view lists entries newest first, with the notes still editable and individual
entries deletable, because the first draft of a note is often written in a hurry:

![The change log view](https://raw.githubusercontent.com/m-dohmen/openToolbox/main/docs/screenshots/change-log.png)

### Where the entries live, and why it matters

With the **records**, not with the settings.

That is a deliberate split, and the same reasoning as everywhere else in this project: settings sit
*outside* the encrypted envelope so the lock screen can show the right title and colours before you
have entered the passphrase — none of that is sensitive. A change note like *"budget corrected after
the audit finding"* is a different matter entirely. It belongs with the data it describes, and in an
encrypted file that means **inside** the envelope, unreadable without the passphrase.

See [Security and Encryption](Security-and-Encryption) for what the envelope does and doesn't cover.

### Turning it off

`auditLog` in Settings → Application. Off, nothing is recorded and saving asks nothing — back to a
single keystroke.

Worth keeping on wherever changes have to be justifiable later: audits, regulated processes,
anything that ends up in front of a steering committee. Worth turning off for a scratch tool where
the dialog is pure friction.

## All three travel with the file

Like every other setting, these live in the saved payload. A file you configure and hand on keeps
your choices — prompts hidden, log recording, version set — for whoever opens it next. There is no
separate configuration to distribute, and no server that could disagree with the file.

## The project changelog — what changed in openToolbox itself

That is the *in-file* change log. For the *project-level* history — what changed in which version
of openToolbox — see [`CHANGELOG.md`](https://github.com/m-dohmen/openToolbox/blob/main/CHANGELOG.md)
in the repo root, alongside the
[GitHub releases](https://github.com/m-dohmen/openToolbox/releases). The in-file log answers "what
did this file do", the project changelog answers "what did openToolbox do". They are different
questions; the saved file should not be the only place that records them.
