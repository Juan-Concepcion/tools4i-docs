---
title: Import RDi Filters
layout: default
parent: Filters
nav_order: 3
permalink: /tools/import-rdi-filters/
---

# Import RDi Filters
{: .no_toc }

The library, object and member filters you built up in RDi, read out of the
workspace and written as Navigate Server filters.
{: .fs-5 .fw-300 }

## What it is for

An RDi user's filter list is a map of the applications they work on, built up one
filter at a time over years. Retyping it is the dullest part of a move, and the part
most likely to be left half done.

**Your workspace is read and never written to.** RDi goes on working with the same
filters.

## Opening it

**Tools4i** in the Activity Bar, then **Filters**, then **Import RDi Filters**. It
is also on the Command Palette by name.

## Saying where they are

One field, and three ways to fill it, the same as the actions import:

| Control | What it does |
|---|---|
| **Find RDi workspaces** | Looks under your home folder for folders that are RDi workspaces and offers what it finds |
| **Browse folder...** | Picks a workspace folder yourself, for one the search does not reach |
| **Browse file...** | Picks a file exported from RDi, or one exported by iSphere |

A file works as well as a workspace, so a colleague's filters reach a machine with
no RDi on it.

## Seeing what it would do

**Show RDi filters** reads what the field names and fills the table. **Nothing is
written yet.**

| Column | What it holds |
|---|---|
| **RDi name** | What the filter is called there |
| **RDi filter string** | The filter exactly as RDi holds it |
| **Target** | Whether it becomes a library, object or member filter |
| **Becomes** | The values it will put on the filter bar here |
| **Kept in** | Which list it is written to |
| **Status** | **New**, **Changed**, **Same** or **Skipped** |
| **Note** | Why it is skipped, or what changed |

Only the rows you tick are written, and the Import button carries the count. A
filter that is skipped cannot be ticked, and its **Note** says why, which is the
part worth reading: a filter left behind silently is the one you discover missing
three weeks later.

## Importing

**Import** writes the ticked filters to the Navigate Server filter list, where they
can be renamed, edited and deleted from
[Tools4i Navigate Server Filters]({{ site.baseurl }}/tools/navigate-server-filters/)
like any other.

## Related

- [Tools4i Navigate Server Filters]({{ site.baseurl }}/tools/navigate-server-filters/)
- [Import RDi Actions]({{ site.baseurl }}/tools/import-rdi-actions/), for the actions
  kept in the same workspace.
