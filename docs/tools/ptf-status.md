---
title: PTF Status
layout: default
parent: System
nav_order: 1
permalink: /tools/ptf-status/
---

# PTF Status
{: .no_toc }

Individual PTFs or whole PTF groups, with the status each one is actually in.
{: .fs-5 .fw-300 }

## What it is for

Answering "do we have that fix" without logging on to a green screen, and answering it
with the distinction that matters: **loaded**, **applied** and **superseded** are
three different answers, and only one of them means the fix is running.

## Opening it

**Tools4i** in the Activity Bar, then **PTF Status**.

| Control | What it does |
|---|---|
| **Mode** | Lists PTFs one by one, or **PTF groups** with their overall status. It also decides what the boxes beside it filter on |
| **PTF ID** | Shows only the ones whose identifier contains this text. Blank means all |
| **Product** | Restricts to a single product, such as the operating system. Blank means all |
| **Limit** | Stops after this many rows, up to 1,000,000. 2000 by default |

**Load** reads them. Run it again after applying or removing PTFs to see the change.
**Cancel** gives up on a lookup. The query runs in a job opened for it alone, so it
ends there too rather than being left to finish unwatched.

Group mode is the one to use when somebody asks whether a cumulative level is in: one
row with an overall status beats four hundred rows you then have to judge.

A profile that is not allowed to read the PTF information is told so in plain words,
in the panel, rather than being shown an empty table. A lookup that cannot run clears
the table and says why, so there are never rows left under a failure that do not
belong to it.

## Reading the result

The **Filter** box narrows across every column shown, and the columns sort.

Only the columns that say something are drawn. An empty column is left out, and one
holding the same value in every row is stated once above the table instead of
repeated down it. An export carries them all regardless.

Reaching **Limit** is not silent: the panel says how many PTFs matched, how many
products are missing from what you can see, and what to change to see them.

**Export** writes the rows currently shown, with the search and the sort applied,
under the date and time they were read. Two shapes, for the two people who ask:

- **CSV**, for a spreadsheet.
- **A report**, which names the system, the connection and the run, and reads as
  something you can hand to a vendor, an auditor, or the person planning the next
  maintenance window.

## Related

- [CVE Exposure]({{ site.baseurl }}/tools/cve-exposure/), which asks the opposite
  question: not what is installed, but what is still open.
- [About Tools4i]({{ site.baseurl }}/tools/about-tools4i/), for the version of the
  extension and the Code for IBM i build it is running on.
