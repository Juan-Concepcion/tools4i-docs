---
title: Import RDi Actions
layout: default
parent: Actions
nav_order: 3
permalink: /tools/import-rdi-actions/
---

# Import RDi Actions
{: .no_toc }

The user actions and compile commands you built up in RDi, read out of the
workspace and written as actions here.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>On this page</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## What it is for

Years of user actions and tuned compile commands sit in an RDi workspace, and none
of it is written down anywhere else. This reads them and writes them as actions
here, so the move does not start from an empty list.

**Your workspace is read and never written to.** RDi goes on working with the same
actions, and you can import again after changing them there.

It is the twin of
[Import PDM Options]({{ site.baseurl }}/tools/import-pdm-options/), and
deliberately so: the same table, the same ticks, the same Import button in the same
place. Knowing one is knowing both.

## Opening it

**Tools4i** in the Activity Bar, then **Actions**, then **Import RDi Actions**. It
is also on the Command Palette by name.

## Saying where they are

One field, and three ways to fill it:

| Control | What it does |
|---|---|
| **Find RDi workspaces** | Looks under your home folder for folders that are RDi workspaces and offers what it finds |
| **Browse folder...** | Picks a workspace folder yourself, for one the search does not reach |
| **Browse file...** | Picks a file exported from RDi, or one exported by iSphere |

A file works as well as a workspace, which is what lets a colleague's actions reach
a machine with no RDi installed on it at all. Files exported by iSphere are read
too.

Changing the field throws the preview away, for the same reason as the PDM panel: a
table read from one workspace and imported against another would write the wrong
thing quietly.

## Seeing what it would do

**Show RDi actions** reads what the field names and fills the table. **Nothing is
written yet.**

| Column | What it holds |
|---|---|
| **RDi name** | What the action is called there |
| **RDi Original Command** | The command exactly as RDi holds it |
| **Becomes** | Whether it is written as a member action or an object action |
| **Types** | The source types it is offered on |
| **Action command** | What the action will run here |
| **Status** | **New**, **Changed**, **Same** or **Skipped** |
| **Note** | Why it is skipped, or what changed |

**Becomes** is not editable here, and that is the difference from the PDM panel.
RDi records which domain an action belongs to, so the kind is known rather than
guessed, and offering you the choice would invite you to contradict the source.

## What comes over with each action

RDi knows more about an action than PDM does, and the extra travels:

- **The types it is offered on**, read from your own named types. A generic name
  such as `RPG*` is spelled out into the types it stands for, which is why the
  **Types** column is worth reading before the import rather than after it.
- **Whether it prompts**, which arrives as a leading question mark.
- **Whether it runs in batch**, which arrives as the submit itself.
- **Single selection only**, which arrives as an action marked to run on one row at
  a time.

A compile command filed under several source types becomes **one** action carrying
all of them, rather than one action per type.

Seven of RDi's variables are read from its Command Execution preferences rather than
from the row you picked. The panel shows those values under the fields, so you can
change them before importing, and writes them into the commands.

## What is left out, and what arrives unticked

Left out, each with the reason in its **Note**:

- Menu separators.
- Anything that would run in a 5250 session.

Brought in but **unticked**, so it takes a deliberate click to write them:

- IBM's own compile commands that you never changed. They are already covered here.
- Anything whose only effect is on a library list.

## Importing

**Import** writes the ticked rows as actions in the Tools4i list and says how many
went. Afterwards they are in
[Tools4i Actions]({{ site.baseurl }}/tools/tools4i-actions/) with everything else,
and the Code for IBM i list is untouched.

Import again whenever RDi changes: the table says what is **New**, what has
**Changed** there, and what is already here and the **Same**. An action you have
edited by hand is never overwritten.

## Related

- [Tools4i Actions]({{ site.baseurl }}/tools/tools4i-actions/)
- [Import PDM Options]({{ site.baseurl }}/tools/import-pdm-options/)
- [Import RDi Filters]({{ site.baseurl }}/tools/import-rdi-filters/), for the
  filters kept in the same workspace.
