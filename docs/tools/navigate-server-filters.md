---
title: Tools4i Navigate Server Filters
layout: default
parent: Filters
nav_order: 1
permalink: /tools/navigate-server-filters/
---

# Tools4i Navigate Server Filters
{: .no_toc }

The searches you run against the server every week, kept by name so they are one
click instead of six fields.
{: .fs-5 .fw-300 }

## What it is for

A filter is nothing more than a set of values for the filter bar, saved so it can be
picked again. Anyone who came from RDi has been doing this for years and misses it
immediately: the library, the source file, the name pattern and the type that
together mean "the batch programs of this application" do not want typing again
every morning.

## Saving one without coming here

Two small buttons sit on the filter bar in
[Navigate Server]({{ site.baseurl }}/tools/navigate-server/), beside the Find
button:

- **Save** keeps what is typed in the bar as a filter. Nothing is asked, and the
  same criteria already saved without a name are not saved twice.
- **Pick** lists your saved filters, and choosing one fills in every field and
  searches, in one step.

Every field is written when a filter is picked, not only the ones it carries, so a
filter never leaves a value behind from the search before it.

## The panel

**Tools4i** in the Activity Bar, then **Filters**, then **Tools4i Navigate Server
Filters**. It is also on the Command Palette by name. This is where filters are
named, edited and thrown away.

**Target** at the top of the bar decides which kind of row the filters on screen are
for: **Library**, **Object** or **Member**. A filter belongs to one of them, because
the fields are not the same: a member filter has a source file and a member name, an
object filter has an object name and an attribute. Where filters exist under another
target, the panel says how many rather than leaving you to wonder.

**Create** opens a form for a filter of the target shown, with the fields that target
actually uses and nothing else. The **Name** is optional: a filter with no name is
still picked by what it holds.

The table sorts by any heading, and a right-click on a row offers **Edit** and
**Delete**. Pick several rows with Ctrl or Shift and the menu offers to delete them
together.

## Related

- [Tools4i Navigate Local Filters]({{ site.baseurl }}/tools/navigate-local-filters/)
- [Import RDi Filters]({{ site.baseurl }}/tools/import-rdi-filters/), to bring over
  the filters you already have there.
- [Navigate Server]({{ site.baseurl }}/tools/navigate-server/)
