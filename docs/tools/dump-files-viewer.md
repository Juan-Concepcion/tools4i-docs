---
title: Dump Files Viewer
layout: default
parent: Spooled files
nav_order: 2
permalink: /tools/dump-files-viewer/
---

# Dump Files Viewer
{: .no_toc }

A program dump read as sections and tabs instead of as ninety pages of printout, with
the source of the failing program opened beside it.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>On this page</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## Opening it

**Tools4i** in the Activity Bar, then **Dump Files Viewer**, then **Import dump
file**: a program dump previously saved from a spooled file. It is broken into
readable sections.

No connection is needed to read a dump you already have, which is what makes this
useful when somebody sends you the evidence instead of the access.

With a connection, there is a shorter way in. A dump left behind by a program that
failed is a spooled file, so **Open in Dump Files Viewer** on its row in the
[Spooled Files Manager]({{ site.baseurl }}/tools/spooled-files-manager/) brings it
straight here, with no download step and nothing left on your disk.

## Details

The dump's own sections: program status, the statement that failed, the call stack and
the rest.

| Control | What it does |
|---|---|
| **Search details** | **Enter** goes to the next match, **Shift+Enter** to the previous, and the arrows do the same |
| **Expand all** / **Collapse all** | Open or close every section |
| **Open source** | The source of the program that failed, at the statement it stopped on |

On a dump of any size, collapsing everything and opening the one section you care about
is how it becomes readable.

## Files

The files the program had open, with their state at the moment of the dump, and the
record buffer each one held.

**Search files**, with the same Enter and Shift+Enter, and **Expand all** and
**Collapse all** for every file's details.

A record buffer can be read as the file's own fields rather than as a block of bytes,
and each file can be opened in the
[File Viewer]({{ site.baseurl }}/tools/file-viewer/) from here.

## Indicators

Every indicator and its value when the program failed, grouped.

**On only** turns a wall of `0` into the handful that matter, which is usually the
whole question. Its search and its expand and collapse pair work on the groups.

## Variables

The program's variables and the values they held.

| Control | What it does |
|---|---|
| **Filter** | Shows only the variables matching the text, looking in the **name, the attributes and the value** |
| **Hide default values** | Drops the variables still holding blanks, zeros or empty, which on a large program is most of them |

Filtering on a value rather than a name is the trick here: you know the wrong number
that reached the file, and this is how you find which variable held it.

## Raw dump

The dump exactly as it came, unparsed. Where to look when a section is not recognized,
or when you want to copy a block of it into a ticket. Its search highlights and steps
through the matches with the arrows.

## The source, at the statement it stopped on

**Open source** opens the source of the program that failed, positioned on the
statement where it stopped. It resolves from the server or from a local project open
in [Navigate Local]({{ site.baseurl }}/tools/navigate-local/), so it works whichever
way you keep your sources.

The dump and the code that produced it end up side by side, which is the whole point.

## A record buffer as fields

On the **Files** tab, a record buffer can be read as the file's own fields rather than
as a block of bytes. The value that was wrong is usually in a field, not at an offset.

Each field is shown with its value **and its hex**, side by side. That matters more
than it sounds: a field that looks empty and a field full of `x'40'` look identical
until you see the bytes, and a packed field that was never initialized shows there and
nowhere else.

**Close** goes back from the fields to the dump.

Each file the program had open can also be opened in the
[File Viewer]({{ site.baseurl }}/tools/file-viewer/) from here, so "what is actually
in that record now" is one click rather than a new investigation.

## Related

- [File Viewer]({{ site.baseurl }}/tools/file-viewer/)
- [Job Log Viewer]({{ site.baseurl }}/tools/job-log-viewer/)
