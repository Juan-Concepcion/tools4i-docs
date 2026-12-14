---
title: Import PDM Options
layout: default
parent: Actions
nav_order: 2
permalink: /tools/import-pdm-options/
---

# Import PDM Options
{: .no_toc }

The two-character options you have typed for twenty years, read out of PDM and
written as actions, so they are on Run Action here.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>On this page</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## What it is for

A shop that has used PDM has a set of user options that nobody thinks about any
more: two letters that compile the thing, two that submit it, two that display what
it last did. Moving to an editor normally means leaving them behind and learning a
new list.

This reads them where they are and writes them as actions, so the codes you already
know are offered by Run Action. Nothing in PDM is changed.

## Opening it

**Tools4i** in the Activity Bar, then **Actions**, then **Import PDM Options**. It
is also on the Command Palette by name, and Run Action offers it when nothing in
either list fits the row you picked.

## Saying where the options are

Three fields name the file your options live in: the **Library**, the **File** and
the **Member**.

If you do not know which that is, you are in good company: PDM records it on a
screen that offers no way to read it back, so a developer who inherited a setup
often has no idea where their own options sit. **Find Files** searches the system
for files shaped like an option file and offers what it finds, saying for each one
why it could be yours. Pick one and the three fields are filled in.

Changing any of the three throws the preview away. A table read from one file and
imported against another would be a quiet way to write the wrong thing.

## Seeing what it would do

**Show Options** reads the file and fills the table. **Nothing is written yet.**

| Column | What it holds |
|---|---|
| **Option** | The two characters you type in PDM |
| **Original command** | The command exactly as PDM holds it |
| **Becomes** | Whether it is written as a member action or an object action |
| **Action command** | What the action will run here, with the variables translated |
| **Status** | **New**, **Changed**, **Same** or **Skipped** |
| **Note** | Why it is skipped, or what changed |

Click a heading to sort, type under one to filter on that column. Only the rows you
tick are written, and the Import button carries the count of them.

**Becomes** can be corrected. PDM does not record whether an option is meant for a
member or for an object, so this is a reading rather than a fact, and where the
reading is wrong you can set it yourself before importing.

**An option that deletes something arrives unticked.** So does anything else worth a
second look. The ticks are the whole safety of this screen: what is not ticked is
not written.

Under the fields sit the values PDM would have supplied from its own screens, such
as the object library a compile writes to, whether an object is replaced, and
whether the work is submitted. They are filled with sensible values and you can
change them before importing, because an option that reads one of them is worth no
more than the value it gets.

## Importing

**Import** writes the ticked rows as actions in the Tools4i list, and says how many
went. Afterwards they are all together in
[Tools4i Actions]({{ site.baseurl }}/tools/tools4i-actions/), where they can be
edited, disabled or deleted like any other.

The Code for IBM i action list is left exactly as it was.

## Importing again later

Run it again whenever PDM changes and the table tells you where you stand: what is
**New**, what has **Changed** in PDM since you imported it, and what is already here
and the **Same**.

**An action you have edited by hand is never overwritten.** That is the rule that
makes a second import safe: your corrections survive it.

An option that an earlier build of Tools4i put in the Code for IBM i list comes back
as **Changed**, with a note saying it moves. Importing it again brings it over to
where the rest of them are.

## What it costs

An imported option is offered by Run Action started from Tools4i, which is the
browsers, the editor and a local source staged to the server. It is not offered by
Code for IBM i's own browsers, because the values a PDM option is built on are
values only this list carries.

That is the whole trade, and it is better said here than discovered later.

## Related

- [Tools4i Actions]({{ site.baseurl }}/tools/tools4i-actions/)
- [Import RDi Actions]({{ site.baseurl }}/tools/import-rdi-actions/)
