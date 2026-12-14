---
title: Tools4i Actions
layout: default
parent: Actions
nav_order: 1
permalink: /tools/tools4i-actions/
---

# Tools4i Actions
{: .no_toc }

Tools4i keeps an action list of its own, alongside the one Code for IBM i keeps.
This is where that list is written, edited and checked.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>On this page</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## What it is for

An action is a command you run against what you picked in a browser: a compile, a
display, a submit. Code for IBM i has had actions for years, and nothing here
replaces them. Tools4i adds a second list, offered beside the first whenever you run
one, for the actions its own list can do more with.

Two reasons that list exists:

- **Four values Code for IBM i has no name for.** The item's description, a member's
  change date, an object's attribute, and whether the row you picked is a member, an
  object or a library. Those are the values the two-character options a shop keeps in
  PDM tend to be built on, so an option brought over from PDM needs them to mean
  what it meant there.
- **A list the panel maintains.** Before this panel there was a file to edit by hand.
  Now there is a table, a form and a right-click menu.

An action that uses one of those four values runs **once per row selected**, so
every row is given its own description, its own date and its own attribute.

## Opening it

**Tools4i** in the Activity Bar, then **Actions**, then **Tools4i Actions**. It is
also on the Command Palette by name, and Run Action offers to open it when nothing
in either list fits the row you picked.

It manages Tools4i's list only. Code for IBM i keeps its own editor for its own
list, and neither touches the other.

## The table

| Column | What it holds |
|---|---|
| **Name** | What the action is called in the picker |
| **Type** | Whether it runs on a member or on an object. The object kind covers a library too |
| **Command** | The command line, with its variables as written |
| **Extensions** | The source types it is offered on. Reads `GLOBAL` where it is offered on all of them |
| **Environment** | Where the command runs |
| **State** | Empty for an action that is on, **Disabled** for one that is not |
| **Selection** | Marked where the action runs on one row at a time |
| **Check** | What the server last said about this action. Empty until you ask |

Click a heading to sort. Type under a heading to filter on that column. Pick several
rows with Ctrl or Shift, and the row menu then offers what makes sense for a batch.

Two of those columns are deliberately blank most of the time. **State** is empty for
every action that is on, which is nearly all of them, because a column reading
"Enabled" eighty times says nothing while a column that is empty except where
something is off says the whole thing at a glance.

## Writing one

**Create** opens an empty form above the table. The form asks for everything at once,
and **nothing is written until you press Save**, so closing it leaves the list as it
was.

| Field | What it decides |
|---|---|
| **Type** | Member or object |
| **Name** | What you see in the picker. It cannot be empty, and it cannot repeat within its kind |
| **Command(s) to run** | What runs. Several lines run in order |
| **Extensions** | The source types this is offered on. Blank means all of them |
| **Environment** | Which environment the command runs in |
| **Refresh** | What the browser refreshes once the action has run |
| **Copy output to file** | Where to put what the command wrote, when you want it kept |
| **Run on protected/read only** | Lets this action be offered on a protected library. Off, it is not |
| **One row at a time** | The action is offered on a single row rather than on a selection |
| **Disabled** | Keeps the action but stops Run Action offering it |

The form lists every variable available for the type you chose, and an action that
uses none of the four extra values says so plainly, which is how you tell whether it
needed this list at all. In the command box **Ctrl+Space** offers the variables that
type has, narrowed by what you have already typed. Saving refuses a command that
asks for a variable the chosen type has no value for, which is the mistake this form
exists to catch.

The rules are deliberately the ones you already know from Code for IBM i's own
editor: the same fields, names that cannot be empty or repeat, and a delete that
asks first.

## Changing one

Everything that acts on a single action is on its right-click menu: **Edit**,
**Copy**, **Rename**, **Enable** or **Disable**, and **Delete**. With several rows
picked the menu offers the ones that make sense for a batch, which is disabling them
and deleting them.

**Disabled** is worth knowing about. It keeps the action whole, with its command, its
types and its name, and only stops Run Action offering it. Use it for an action whose
command exists on the system you work on some days and not on others, or for one you
want out of the picker for a while. The same menu puts it back.

## Asking the server whether they would run

**Validate against the server** checks every action in the list against the system
you are connected to now: whether that system has the command at all, and whether
the command can run without a 5250 screen in front of it. **Nothing is changed by the
check.**

The answers land in the **Check** column, with a line above saying how many of each.
That is a column rather than a dialog on purpose, because it makes the whole repair a
single pass: filter the column to the ones that failed, click the first row,
Shift-click the last, right-click, disable or delete them together.

It covers everything in the list, including the actions you wrote by hand. Run it
again on another connection and the answers are that system's, not the last one's.
This is also why importing does not ask the system anything: those two questions are
about one system, while an action list is offered on all of them.

## Where these actions show up

Everywhere Run Action is started from Tools4i: the browsers, the editor, and a local
source staged to the server. Both lists are offered together, narrowed to the ones
that take the source type in front of you.

They are not offered by Code for IBM i's own browsers, which keep to their own list.
That is the cost of the four extra values, and it is worth stating rather than
discovering.

## Related

- [Import PDM Options]({{ site.baseurl }}/tools/import-pdm-options/)
- [Import RDi Actions]({{ site.baseurl }}/tools/import-rdi-actions/)
- [Navigate Server]({{ site.baseurl }}/tools/navigate-server/), where most actions
  are run from.
