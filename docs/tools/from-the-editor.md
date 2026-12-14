---
title: From the editor
layout: default
nav_order: 19
permalink: /tools/from-the-editor/
---

# From the editor
{: .no_toc }

Six entries Tools4i adds to the editor's own right-click menu, so the source you are
reading can answer its own questions, and be built, without a trip to a panel.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>On this page</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## Where they appear

Open a source and right-click in the text. The Tools4i entries sit together in their
own group, and **each one appears only when it applies**:

| Entry | Appears when |
|---|---|
| **Run Action...** | The file open is a source member on the server and a connection is up |
| **Extract SQL to Run** | The source is RPG or CL |
| **Copy Source to Location...** | The file open is a source member on the server |
| **Download Source to Local Project...** | The same |
| **File Viewer** | The same |
| **Open Referenced Object Source** | Something is selected in the editor |

So a local file shows fewer entries than a member, and the submenu for a referenced
object only turns up once you have selected a name. Nothing is offered that would fail
if you clicked it.

## Run Action...

Builds the source you are reading without going back to a browser to find it again.

Both action lists are offered at once, Tools4i's own next to the ones Code for IBM i
already had, narrowed to the ones written for the source type in front of you. What
happens then is exactly what happens from Navigate Server, because it is the same
picker: the protected-library check, the production rule, the PDM variables, and a
member whose library builds elsewhere copied into the compile library first.

An unsaved member asks to be saved, as it always has.

A local file is refused here rather than quietly sent to the server. **Run Action on
Server**, in [Navigate Local]({{ site.baseurl }}/tools/navigate-local/), is the door
for that, and it stages the source into the project's library first.

## Extract SQL to Run

An RPG or CL program that builds its query in pieces, line by line, is readable only
by the compiler. This turns it back into a statement.

**Select the lines** where the source assembles the query and the statement opens as
SQL, ready to run, with the values the program supplies left as **markers to fill
in**. Every line of the result says which source line it came from, so a statement
assembled from fourteen places can still be traced back.

**With nothing selected**, an RPG source offers the statements it holds, written out
in full. That is the fastest way to see what a program really sends to the database.

The point is comprehension, not execution: what you get is a statement you can read,
run, and explain to somebody.

## Copy Source to Location...

Copies the member you are reading to another library or source file, without going
back to a browser to find it again.

## Download Source to Local Project...

Brings the member into a local project folder, with the metadata that lets it be sent
back later.

## File Viewer

Opens [File Viewer]({{ site.baseurl }}/tools/file-viewer/) from the source you are
reading, which is the jump from the code to the data it works on.

## Open Referenced Object Source

Select a program name, a copybook name or an object name in the code, and the submenu
offers two places to look for its source:

| Entry | Where it looks |
|---|---|
| **From Server** | Resolved in library-list order, which means **the same member the compiler would take** |
| **From Local** | In the project folder open in [Navigate Local]({{ site.baseurl }}/tools/navigate-local/) |

The library-list rule is the valuable part. On a system with four copies of the same
program in four libraries, "which one is this call actually reaching" is a question
the editor can now answer by opening it.

## Related

- [Navigate Server]({{ site.baseurl }}/tools/navigate-server/)
- [Navigate Local]({{ site.baseurl }}/tools/navigate-local/)
- [File Viewer]({{ site.baseurl }}/tools/file-viewer/)
- [Tools4i Actions]({{ site.baseurl }}/tools/tools4i-actions/), for the list Run
  Action offers beside Code for IBM i's own.
