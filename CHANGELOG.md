# Changelog

All notable changes to Tools4i are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Every version requires the
[Code for IBM i](https://marketplace.visualstudio.com/items?itemName=HalcyonTechLtd.code-for-ibmi)
extension and an active connection.

## [1.3.1] - 2026-12-13

### Fixed
- **PTF Status says what the row limit left out.** Reaching Max rows gives the
  number of PTFs that matched, how many products are missing from the list, and
  what to change to see them.
- **A profile that may not read the PTF information is told so in plain words**,
  in the panel itself.
- **PTF Status drops the columns that say nothing.** An empty column is not
  drawn, and one with the same value in every row is said once above the table.
  The export keeps them all.
- **A refusal from the audit journal reads as a sentence.** Review Authority
  Failures says what to check on the system, and leaves the database code and
  the routine name in the log.
- **A failure in a panel is recorded in the log.** Review Authority Failures,
  Journal Viewer, SavF Manager and Procedure Change Impact Analysis write what
  was asked for and what came back.
- **A lookup that cannot run clears the table.** PTF Status, Review Authority
  Failures, Journal Viewer, SavF Manager and Procedure Change Impact Analysis
  leave no rows under the failure, and say why in the panel. An export or a copy
  that fails leaves the list alone.
- **Giving up on a PTF lookup stops it on the server.** The query runs in a job
  of its own, and Cancel ends it there.
- **An exported list carries the moment it was taken in its name.** Review
  Authority Failures, Journal Viewer, File Viewer, SavF Manager, PTF Status and
  Procedure Change Impact Analysis offer the file under the date and time.
- **An exported list reads like the table it came from.** The headings in the
  file are the ones on screen, not the names the database uses, and File Viewer
  follows its Long names switch.
- **The log marks as failures only what actually failed.** File Viewer deletes
  its work file before building it, and those four refusals a run are notes.
- **A partition with no route out to IBM says so in plain words.** The CVE check
  made from the server names the cause and points at the local route, and keeps
  the error itself in the log.
- **The diagnostics log carries the query a panel runs in a job of its own**,
  beside the small calls around it.
- **The PTF list exports as a report as well as a spreadsheet**, and the report
  names the system, the connection and the run.
- **Auxiliary buttons across the panels look auxiliary.** File Viewer, Review
  Authority Failures, Journal Viewer, PTF Status, Procedure Change Impact
  Analysis and SavF Manager draw the quieter style for the quieter actions.
- **Reopen panels on startup now reaches the newest panels.** Tools4i Actions,
  Import RDi Filters, Import PDM Options, Import RDi Actions and CVE Exposure
  follow the setting like the rest.
- **Panels reopened at startup come back in the order they were left in.** The
  tabs sit where you put them, and stay there from one start to the next.
- **Copying a source member works again, and asks before it replaces one.** The
  copy keeps the source type unless you type another, and the library it lands
  in is checked against your protected list first.
- **Copy to library checks where the members are going.** The destination is
  weighed against your protected libraries and production connections before
  anything is copied.
- **A prefilled library list keeps your current library.** Object Change Impact
  Analysis, Procedure Change Impact Analysis, Object & Sources and Sync with
  Library offer it in the position it holds in the list. Sync with Library
  leaves out the library you picked to compare.
- **Library Compile Order offers your own libraries, not the system's.** Opened
  from a library, its reference list carries the user portion, and the current
  library with it.
- **Searching source for several words works on any system**, whatever character
  set it runs in. The connection is asked once which locale lets a search
  through, and that one is used from then on.
- **A regular expression runs where it can be carried faithfully**, and says so
  where it cannot.
- **Open Source knows what it is opening again.** Across the analysis panels a
  member opens with its source type, and File Impact and Level Check say when
  the source an object names is no longer there.
- **A source folder records the width of the whole record**, the sequence number
  and the date included. A folder written by an earlier version shows the
  difference in Compare and Sync until you take the server value.
- **Run Action from an analysis offers the right actions again.** File Impact
  and Level Check read the source type from the system, and offer the actions
  written for it.
- **A member compiled into another library keeps its full lines.** The copy is
  made at the full record width of the original.

### Added
- **CVE Exposure, a new panel under System.** It takes the vulnerabilities IBM
  published for your release and says of each one whether the fix is in force
  here, missing, not applicable, or beyond telling. Every row carries its reason
  and a link to IBM's own bulletin.
- **A superseded PTF counts as the fix being in force**, and a PTF group is
  judged by the level actually installed.
- **The catalog is downloaded once and reused for every server.** Partitions
  checked against the same snapshot can be compared, and nothing is read until a
  button is pressed.
- **Reaching IBM for that catalog is the only part of Tools4i that leaves your
  network, and it is off until you turn it on.** Nothing about your system is
  sent, and the one address it uses sits in the settings for you to read.
- **Where a workstation cannot reach the internet, the partition can be asked
  instead.** Your system decides whether to reach IBM and where; Tools4i never
  names an address.
- **Where your system carries IBM's own CVE services, checking on the server
  gives full verdicts**, judged here against your PTFs by the same engine that
  judges a downloaded catalog.
- **Where those services are not installed, the panel says so once and names
  them**, with the PTF group that brings them and the other way to get verdicts
  today.
- **How far back to ask for is yours to set, and to change for one run.** Six
  months to start with, shown in the panel beside the button.
- **That request runs in a job of its own, and Stop waiting ends it there too.**
  Your own connection is never the one at stake.
- **Where the catalog is kept on your machine is yours to choose.** Point it at
  a shared folder and one workstation downloads while the rest read.
- **A CVE is ruled out only when this system confirms the product is absent.**
  Where that cannot be read it stays on your list, with the reason beside it.
- **Every CVE says which product it is about.** A Product column carries the
  licensed program the bulletin names, and typing part of a name narrows the
  table to it.
- **The counts by severity filter as well as count.** Critical, High, Medium and
  Low sit under the verdicts and work the same way.
- **What the table shows exports as CSV or as a report**, carrying exactly the
  rows on screen, under the date and time the check was run.
- **The Markdown export is a report you can hand to management.** It opens with
  every value it was built from, each one named, then the counts by status and
  severity and what each status means.
- **Sync Local Project uploads or downloads everything at once.** Two buttons
  sit above the list, and they act on exactly what it shows.
- **A project that has never been uploaded can go up in one go.** The source
  file is created as the member goes up, and a library that is not on the server
  is offered before anything is written to it.
- **Open a program dump straight from the spooled file list.** A dump left
  behind by a program that failed opens in the Dump Files Viewer from its own
  right-click menu, with no download and no file on your disk.
- **Bring your PDM options over.** If you keep two-character options in PDM,
  Tools4i can read them and write them as actions, so the codes you already type
  are on Run Action. It is one screen: say where your option file is, press Show
  Options, and a table says what each one would become before anything is
  written. Sort it by any heading and filter it by any column. If you do not
  know where your options are, **Find Files** searches the system and offers
  what it finds, saying why each one could be yours. An option that deletes
  something arrives unticked. Import it again later and the table tells you what
  is new, what changed in PDM, and what is already there; an action you have
  edited by hand is never overwritten. Open it from the sidebar under
  **Actions**, from the Command Palette, or from Run Action itself when nothing
  fits the row you picked. Everything an import writes goes into Tools4i's own
  list, so afterwards it is all together in **Tools4i Actions**, and the Code
  for IBM i list is left exactly as it was. An option an earlier build put in
  that list comes back as changed, with a note saying it moves, so importing it
  again brings it over. The cost of that is worth stating: an imported option is
  offered by Run Action started from Tools4i, the editor and a local source
  included, and not by Code for IBM i's own browsers.
- **And the actions you kept in RDi.** **Import RDi Actions** reads the user
  actions and compile commands out of an RDi workspace and writes them as
  actions here. Same screen, same table, same Import button as the PDM one: say
  which workspace, press Show RDi actions, and nothing is written until you tick
  and press Import. **Find RDi workspaces** looks under your home folder and
  offers what it finds, and Browse takes you to one it missed. What RDi knows
  comes over with each action: the types it is offered on, read from your own
  named types, with a generic one such as `RPG*` spelled out; whether it
  prompts, which arrives as a leading question mark; and whether it runs in
  batch, which arrives as the submit itself. A compile command filed under
  several source types becomes one action carrying all of them, and one marked
  Single selection only keeps that mark. Left out with the reason: menu
  separators, and anything that would run in a 5250 session. Arriving unticked:
  IBM's own compile commands you never changed, and anything whose only effect
  is on a library list. Seven of RDi's variables read its Command Execution
  preferences rather than the selected row, so the panel shows them and writes
  them into the commands. Your workspace is read and never written to, so RDi
  keeps working with the same actions and you can import again after changing
  them there.
- **An action can run on one row at a time.** Tick **One row at a time** on the
  form and Run Action offers it on a single row. An RDi action marked Single
  selection only arrives with it set.
- **Import from a workspace or from an exported file.** The RDi import takes
  either, so a colleague's actions come over to a machine with no RDi on it.
  Files exported by iSphere are read too.
- **An action can be switched off without losing it.** A Tools4i action can be
  marked **Disabled**: it stays in the list with its command, its types and its
  name, and Run Action stops offering it. Use it for one whose command does not
  exist on the system you work on today but does on another, or for one you want
  out of the way for a while. It is on each row's right-click menu, on a
  selection of rows at once, and as a box on the form. The same menu puts it
  back.
- **Ask the server whether your actions would run.** **Validate against the
  server**, in the Tools4i Actions panel, checks every action in the list
  against the system you are connected to: whether that system has the command
  at all, and whether the command can run without a 5250 screen. Nothing is
  changed by the check. The answers land in a **Check** column, with a line
  saying how many of each, so you can filter that column, pick the rows and
  disable or delete them in one go. It covers everything in the list, including
  actions you wrote by hand. Run it again on another connection and the answers
  are that system's. This is also why importing no longer asks the system
  anything: those two questions are about one system, while an action list is
  offered on all of them.
- **Write your own actions for Run Action.** Tools4i keeps a second action list
  of its own, and both lists appear together when you run one. What an action in
  that list can use is four values Code for IBM i has no name for: the item
  description, a member's change date, an object's attribute, and whether the
  row is a member, an object or a library. Those are the values the options a
  shop keeps in PDM tend to be built on. An action that uses one of them runs
  once per selected row, so every row gets its own values.
- **Manage that list from a panel.** **Tools4i Actions**, under Actions in the
  sidebar or on the Command Palette, creates, edits, copies, renames and deletes
  those actions one at a time, so the list no longer has to be written as JSON
  by hand. Create sits above the table and the rest is on each row's right-click
  menu. It manages Tools4i's list only; Code for IBM i keeps its own editor for
  its own. The rules are deliberately the ones you already know from there: a
  name cannot be empty or repeat within its kind, a delete asks first, and the
  form holds the same fields. The form lists every variable available, and an
  action using none of the four extra values says so. Click a heading to sort,
  type under one to filter on that column, and pick several rows with Ctrl or
  Shift to delete a batch in one go. In the command box, Ctrl+Space offers the
  variables available for the chosen type, narrowed by what you have typed, and
  saving refuses a command that asks for a variable the chosen type has no value
  for. The form is a dialog over the table that asks for everything at once, and
  nothing is written until you press Save.
- **Run an action on the source you have open.** **Run Action** is on the
  editor's right-click menu and in the Command Palette, and it offers both lists
  at once: the actions you brought over from PDM next to the ones Code for IBM i
  already had, narrowed to the ones that take the source type in front of you.
  What happens next is what happens from Navigate Server, because it is the same
  picker: the protected-library check, the production rule, the PDM variables,
  and a member whose library builds elsewhere copied into the compile library
  first. An unsaved member asks to be saved, as it always has. A local file is
  refused rather than sent to the server: **Run Action on Local Source** is the
  door for that.
- **And on a whole selection.** **Run Action** is on the right-click menu of a
  selection in Navigate Server now, for several source members, several objects
  or several libraries, where before it was there only when exactly one row was
  picked and a batch of ten had to be run ten times. Only the actions that fit
  every row are offered, so a selection of mixed source types is left with the
  ones written for any type. A member whose library builds into another one is
  copied there and run on its own, as it already was alone: a selection of three
  leaves the same three objects as running the three one at a time. If a copy
  cannot be made, the run stops there and names the row it stopped at, instead
  of repeating the same refusal once per row left.
- **And on a local source.** **Run Action on Server**, in Navigate Local, used
  to offer only Code for IBM i's actions. It offers both lists now, and applies
  the rest of what Run Action applies everywhere else: the protected-library
  check and, on a production connection, the rule that makes every line ask
  first. The PDM variables are read once the source is on the server, so an
  action built on a member's description or change date gets the staged member's
  own values. The question comes before the upload: if nothing you want is
  there, nothing has been sent. If no action takes the source type at all, it
  says so and offers to open either list.
- **Every search records what it chose before it runs**: the engine, how the
  terms were combined, and the locale.
- **Every Run Action records what it ran and where it started**: the action, the
  member, object or library it ran on, the library a build went to, and which
  panel or the editor it was started from. Open either with **Tools4i: Show
  Diagnostics Log**.
- **Report a bug from the About panel**: it opens a new issue with the build,
  the system release, the character sets and the QShell locale already filled
  in, and asks for the diagnostics log with a reminder to read it first, since
  an issue is public.
- **Run Action on an object or a library**, not only on a source member. It
  appears on both context menus in Navigate Server, and offers the actions
  written for objects, which is the same action that covers a library.
- **Keep the filters you search with.** Two buttons on the filter bar, in
  Navigate Server and in Navigate Local: one saves what is typed, the other
  picks a saved filter, fills in the fields and searches in one step. A local
  filter carries its project folder, so picking one opens that project as well.
  Name them and edit them under Filters in the sidebar.
- **Bring your RDi filters over.** **Import RDi Filters** reads the library,
  object and member filters kept in an RDi workspace, in a file exported from
  RDi, or in one exported by iSphere, and writes them as Navigate Server
  filters. A table says what each one would become, and why a filter is left
  out, before anything is written.

### Changed
- **Run Action started from Tools4i obeys the protection rules.** An action is
  offered on a protected library only when it is marked to run on protected
  targets. On a connection treated as production, every command asks for
  confirmation before it runs, and one that deletes, clears, removes,
  reorganizes or restores is blocked. Code for IBM i's own Run Action, in its
  browsers and in the editor, is unchanged.
- **A member that builds into another library is copied only once an action has
  been chosen.** Canceling the list, or finding that nothing fits, now leaves
  nothing behind.
- **About says what the extension is talking to**, not only what it is: the
  connection, the system release, every character set in use and the QShell
  locale a search settled on. The rows stay on screen before a connection
  exists, so the panel is worth a screenshot either way.

## [1.3.0] - 2026-11-01

### Added
- **A dependency can record which column feeds which**, so the model holds where
  a value comes from. Name the columns as you draw it, fill them in later, or
  leave them for when you know.
- **The columns offered are the ones whose value fits where it is going**, by
  type and by size. A tick beside each pair opens the list to every column when
  you know better than the model does.
- **A link between two tables knows what it is**: a foreign key while its
  columns are the same type on both sides, a dependency when they are not.
  Settled whenever the columns change, and said at the time, naming the two
  columns that decided it.
- **Two sources selected compare with each other**, from one entry that appears
  in the menu when there are exactly two of them, on the server and on this
  machine alike.
- **Draw a dependency on the diagram**: Ctrl and Alt, click the item that
  depends, then the one it depends on. An arrow follows the cursor, and the link
  opens ready for its columns.
- **The toolbar says when the data model has changes waiting**, and the mark
  opens the list of what they are, with Save and Discard alongside it wherever
  that list is shown.
- **Compare a source with whatever you like**: the file open in the editor, a
  stream file, a file on this machine, or another member, with this one's own
  path already filled in. The same five choices sit on a member and on a local
  file.
- **Several libraries at once download their sources, generate their metadata
  and copy their names**, with one folder to choose and one pass for all of
  them.
- **A custom layout opens as SQL**, with those columns typed and ready to be
  filtered, totaled or joined. It carries the filters on the grid, so it brings
  back the rows you were looking at.
- **Arrows move a field a byte at a time**, carrying the rest of the layout
  along, ten at a time with Shift.
- **Shift reaches further on the row buttons**: a field jumps to the top or the
  bottom of the list, and Remove takes that field and every row under it, naming
  what went.
- **Refresh keeps the filters you typed in the headings and the column you
  sorted on**, so you can watch one row change without setting the view up
  again.
- **The note explaining a tab opens from a question mark**, instead of standing
  above the work.
- **The line between the field definitions and the data can be dragged**, to
  give the room to whichever of the two you are working on. Double-click it to
  put it back.
- **A job log downloaded as text with another tool opens in the Job Log
  Viewer**, with the same filters, search and details as any other.

### Changed
- **Check on server reads the whole relationship**: every column it names, the
  type on each side, and the link itself, be it a constraint, a view over a
  table, a logical over its physical or an index over its table. It only looks,
  and reads the catalog, so any size costs the same.
- **Clicking a line in the diagram tells you the whole of it**: how it was
  recorded, how it is drawn, its column pairs with the type on each side, and
  whether each pair fits.
- **A line in the diagram says where the link came from and what it is.** The
  dash tells extracted from added by hand from worked out, and the head tells a
  foreign key from a dependency and names columns that fit. An exported image
  and an exported document read the same way, legend included.
- **Clicking a menu group runs the option you nearly always want**: a library's
  Download brings its sources, Navigate lists them, Copy Name copies the plain
  name, and a member comes down inside its library and source file. The arrow
  still opens the group for everything else.
- **Downloading a library is several times faster**, and brings back exactly the
  same sources, in every character set, with any member it cannot fetch still
  named.
- **Download All in Sources Sync is several times faster too**, and a member it
  cannot bring that way is still fetched on its own.
- **Copying members to another library is much quicker**, copying the ones you
  picked together instead of one at a time, and still naming any that could not
  be copied.
- **A copy that would replace members already in the target library says so
  first**, naming how many and which, so a mistyped library name costs nothing.
- **Tools4i leaves your library list alone**, and is quicker for it. Copying,
  deleting, renaming, uploading and the rest all keep the list exactly as you
  set it. Only running your own project commands still applies it, because that
  is what they expect.
- **Looking up what a library holds takes one question instead of five**, so
  downloads, syncs and dependency scans start working sooner.
- **The Data Model builds quicker on a large library**, reading many source
  members in one trip instead of one trip each.
- **A job log of any size scrolls smoothly**, right to the last message. In a
  log that large each message is kept to one line, with the rest of a long one
  in its tooltip and in the detail it opens.

### Fixed
- **The list of messages on a queue uses the whole panel**, and grows with the
  window.
- **The help of a message reads the way the system shows it**, broken into its
  Cause and its Recovery, with each step on its own line, in the job log and in
  the message queue alike.
- **The type badge on an item is crisp at any size**, on the canvas, in the
  legend and in an exported image, however large you export it.
- **The list of unsaved changes ends with the actions taken**, which is what
  saving keeps and discarding drops. A panel left open while another one saved
  puts its mark right as soon as you ask it what is waiting.
- **Downloading a library brings every source file it holds**, whatever each one
  is named, leaving out only compile listings and the library's own properties.
  The dependency graph reads them too.
- **The library list in Job Info describes the job you are looking at**, read
  from the same job report as the other details.
- **Custom fields line up on a file whose columns are not all text**, with each
  position taken from the width that column really occupies. A layout saved
  earlier will need those fields moving back, which the new arrows do in a
  couple of clicks.
- **A date kept in a numeric field shows as a date**, packed or zoned, and a
  six-digit date comes out with no extra digits in front.
- **An ISO date reads the way RPG writes one**, eight digits with the century in
  them, in the tab and in the SQL alike. A six-digit field marked that way keeps
  reading as it did.
- **A view defined in a source member brings its columns**, the long name and
  the short one, so it can be the far side of a dependency's columns like any
  table.
- **A dependency already recorded is not added a second time**, and says so.
- **A dependency shows its columns everywhere the relationship does**, in the
  diagram and when two models are compared.
- **The list of candidate columns scrolls and stays on screen.** It opens on the
  field, narrows as you type, walks with the arrow keys, and shows each column's
  type beside its name.
- **A right-click submenu stays on screen** near the bottom or the right of the
  window, measured as it opens so that a long option counts for its real width.
- **The list of values a box remembers stays open while you scroll it**, by its
  scrollbar or by the wheel, and closes as soon as you click away.
- **The Stored Procedures Manager lists quickly when a routine's program lives
  in a system library**, asking for the programs the routines name rather than
  everything that library holds.
- **A record that does not fit a custom layout says so in the cell**, in the tab
  and in the SQL it generates alike, so a file that keeps a different record per
  key reads cleanly throughout.

## [1.2.8] - 2026-09-19

### Added
- **Duplicating a spooled file starts switched off**, and the copy options say so
  and take you to the setting that decides how it should be done.
- **Duplicating a spooled file asks before creating the program it uses**, naming
  it and the library it goes in.
- **The extension page links to this repository**, where the source of that
  program is published for anyone to read.

### Fixed
- **Copying a spooled file works with older duplicate commands too**, and the
  message says when the copies keep their original owner.
- **A copy that cannot be made gives you the reason in one line**, with the whole
  job log still in the Tools4i output.
- **The Spooled Files setting names the program Tools4i creates**, the same name
  this repository publishes.

## [1.2.7] - 2026-09-17

### Added
- **Restore defaults, section by section.** Each section of Tools Settings can go
  back to what Tools4i ships, today and after every update.

### Fixed
- **A library list survives Load and Apply.** Load copies what the connection
  holds, and Apply puts it on the job exactly as written, `QTEMP` and the
  project's own library included.
- **Find applies a library list without stopping to ask.** Anything left out is
  said in passing.
- **A project's libraries apply to the project you come back to**, not only to one
  you switch to.
- **Implied foreign key candidates belong to the model they were found in.**
  Change model, or extract over one, and the list starts again for what is on
  screen.
- **Downloading a printer file as PDF says what it needs first**, before asking
  where to save it, and offers to set it.
- **Settings save right after an update.** Tools Settings offers to reload the
  window as soon as it sees settings the window has yet to learn, and saves
  everything else in the meantime.
- **Your settings hold what you chose.** Saving writes what you changed, so a
  setting left as it comes keeps following Tools4i, improvements to it included.
- **Every setting does what it describes**, in Object & Sources, Spooled Files and
  the Data Model.

### Changed
- **The member route keeps the source it stages.** There the member is the source,
  so keeping it is no longer a setting. The temporary source route still chooses,
  through **Remove Temporary Source**.

## [1.2.6] - 2026-09-16

### Added
- **Extract SQL to Run: the query a program builds, ready to run.** Select the
  lines that assemble it and the statement opens ready to run, with the values the
  program supplies left as markers to fill in.
  - **Every line says which source line it came from**, so the statement reads
    straight against the program it came out of.
  - **RPG and CL, fixed format or free.** With nothing selected, an RPG source
    offers the statements it holds written out in full.
- **A project and a library carry their own libraries.**
  - **Navigate Local, Project Properties** holds the source library, the library a
    build writes to, and the library list it needs, with **Apply** and **Load**.
  - **A project library can be named instead of fixed**, so a shared project suits
    each developer.
  - **Compile on Server builds into the project's own library**, and can put its
    libraries in force first.
  - **Navigate Server: a library carries its own properties too**, kept in the
    library so the whole team sees them.
  - **Run Action can build into another library**, from a copy of the member that
    keeps its own name, with the errors still on the source you are editing.
  - **Project Commands, the list that prepares a project.** Run them all, resume
    where the last run stopped, or try one on its own.
  - **Server Sync: a project and its library swap properties**, either way, from
    **Actions**.
  - **Open the properties as they are stored**, and the section follows what you
    edit by hand. It says what it cannot use when the file is edited by hand: an
    unknown entry, one written twice, or a line it cannot read.
  - **Applying a library list checks the libraries are there first**, and says
    which are not. The current library is left alone unless you ask for it.
- **Navigate Server and Navigate Local: create a new source**, from the bar or a
  row's menu. The source file or folder is offered if it isn't there yet, and the
  new source opens ready to write.
- **Tools Settings**
  - **A list can be read from a file.** **Import** fills it from a spreadsheet or a
    text file.
  - **Every section folds**, and a search still reaches inside.
- **Data Model**
  - **Query definitions come into the model**, each an item of its own: what it
    reads, what it writes, and drawable on a diagram.
  - **Correct the columns of a relationship you added.** Relationship Info offers
    **Edit columns**: add a pair, drop one, change a side or reorder them.
  - **Items excluded**, a tab in the Extractor and the Editor for what you have set
    aside.
  - **Exclude sits beside Delete.** Exclude keeps an item out of every extraction;
    Delete just removes it, so the next one brings it back.
  - **A missing referenced item can be fetched from the server**, from the list
    itself.
  - **The unsaved marker opens a summary of what is waiting.** Click **Unsaved
    changes** in any panel to see what Save would keep and Discard would undo, as a
    list of counts by part of the model, dictionary and classifications included.
    Open the part you want, or expand them all.
  - **Data Model Viewer: opening a saved diagram shows the list**, with when each
    was saved and how much it holds, with the usual sorting and filters.
  - **Data Model Viewer: the type filters fold into one Item Types button**,
    freeing the toolbar. It carries the count while any type is hidden.
  - **Data Model Comparison: queries are compared when you ask for them.**
- **Object & Sources**
  - **Copybooks and test sources are set aside by default**, so the comparison
    keeps to what builds an object. Two skip rules on screen, yours to clear.
  - **The source attribute rule takes wildcards**, so one entry covers a whole
    family of copybook types.
  - **The count line says what was read and what the skip rules leave in view**,
    and follows the rules as you change them.
  - **Rows kept out of the comparison read as set aside rather than as a problem**,
    each with its reason in its own column.
- **Upload Local Project**
  - **Quick filters on both tables**, with the count saying how many of the total
    are showing.
  - **Two local sources that are one member are marked**, here and in Navigate
    Local: names in one folder differing only by extension are the same member on
    the server.
- **Dump**
  - **Every source it opens asks where from**: program source, file definition and
    buffer layout, from the server or a local project. A layout read locally needs
    no connection.
  - **Each file has its own Open source**, for the definition it was built from.

### Changed
- **Transfer follows the project's properties.**
  - **Uploading a project offers the library its properties name**, resolving a
    library named per developer rather than the one it was downloaded from.
  - **Downloading a library records it with the project**, so the project arrives
    configured.
  - **Sync Local Project fills the library from the folder you choose.**
- **Navigate Local**
  - **A tab is named after its project**, so several open at once tell each other
    apart.
  - **Copying a source starts beside the original**, ready for a variant next to it
    or the matching subfolder of another project.
- **Data Model**
  - **The health tab keeps two questions apart**: what the model is missing, and
    every relationship still pointing at it, with who needs it and how.
  - **Copy name reads the same everywhere**: the format first, then what to copy.
  - **Item menus are grouped by what each choice costs.**
  - **The Editor's tab carries the unsaved dot too**, so pending changes show even
    from the background.
  - **Discard says what it would throw away**, counted by part of the model. Every
    panel asks the same way.
  - **A multi-format logical file is marked the same way everywhere.**
  - **Implied foreign keys**
    - **A search and its findings are kept with the model** and travel with it. The
      list, the readings taken from the data and the candidates you turned down are
      all there next time. Nothing joins your items or diagrams until you accept it.
    - **Searching again, or checking the data again, asks first**, and says what it
      is about to replace.
    - **The Extractor and the Editor offer the same candidates**, found and judged
      the same way.
- **Object & Sources: an analysis opened from a file says how much it holds.**
- **Scan Server Sources: the note on how you are searching speaks only when it has
  advice**, which is that for the terms you have entered, the other way is likely
  to be quicker.
- **Native Query Info: the definition tab says a batch job is printing it**, and
  how long that takes. Open the tab again to retry.
- **Tools Settings: a switch is named after what it turns on**, and a field holding
  a list takes the full width.

### Fixed
- **Source types and members**
  - **Every source member is listed and counted, typed or not**, in Navigate
    Server, Object & Sources, Library Compile Order and the commands that open an
    object's source. A member with no type says so, and its group is on the summary
    to click.
  - **A member with no source type makes the round trip**: downloaded, listed,
    paired by Sync Local Project, and uploaded back as it was.
  - **Downloading a library keeps to its source files.**
- **Object & Sources**
  - **Every member of a name is listed and counted**, however many source files
    share it, each paired with the object of its own kind.
  - **A name with more than one counterpart pairs the same way every time.** An
    object is judged against its most recent source, a member against its oldest
    object, so a rebuild that is due is reported as due.
  - **A library's own source files are no longer counted as objects missing a
    source**, and say why, so the totals add up.
  - **A DDM file is no longer reported as an object whose source is missing**, and
    says why: it is created by a command, never built from a source member.
  - **An SQL procedure or function is paired with what it built.**
- **Data Model**
  - **A library is extracted and compared on its data files**, whole library or
    name pattern.
  - **Data Model Comparison: library against library offers the actions that fit
    it**, leaving out the model's own Save and Discard.
- **Dump**
  - **A field declared with only a length reads as the character field it is**,
    here and in the Data Model's extraction from native sources.
  - **Hide default values hides a packed zero and a date nobody set.**
- **Open Referenced Object Source, from local, looks where you are working**: the
  projects open in Navigate Local, left to right, and then the folder open in VS
  Code.

## [1.2.5] - 2026-09-05

### Added
- **Scan Server Sources: a second way to search.** **IBM i Native Search** has the
  server search its own source, several times faster over a large library, for one
  plain-text term. Picked from the gear beside the options or set as your default.
  - The panel offers only what the chosen way supports, so a search always runs as
    it reads on screen.
  - Where the server cannot offer it, the panel is set to **Unix Search** and waits
    for you.
  - It says when the other way would be faster, before the waiting starts.
- **Data Model Comparison**
  - **Four tabs.** Differences are split into **Items**, **Dependencies**,
    **Processes** and **Diagrams**, each listing what it is about the way the Data
    Model Editor lists it. The Items tab now shows one row per object rather than
    one per column.
  - **Processes and diagrams are compared**: added, removed, renamed, and covering
    a different set of objects. Between two model files, the only side that carries
    them.
  - **Apply a change.** The badge in the **To do** column makes the change it
    names. Everything applied stays unsaved until you save it in the Data Model
    Editor.
  - **Replace or merge.** A process or diagram both models have offers both:
    **replace** takes the other version, **merge** adds to what is already there.
  - **Open a row.** Double-click to see the object or dependency in the same views
    the Data Model Editor uses, marked up with every difference in it.
  - **Processes and Diagrams show two tables**: the list on the left, the objects
    the chosen one covers or draws on the right.
  - **Impact**: what a change reaches beyond the model, meaning programs that may
    need recompiling, glossary entries, and the diagrams and processes the object
    appears in.
- **File Viewer, RPG data structure.** Initializing from the first record uses the
  first record **as shown** in the Data tab, with its filters and its sort.
- **Tooltips everywhere.** Every button, box, tab and tick box explains what it
  does on hover, and every entry box shows an example or its default.
- **Procedure Change Impact Analysis**
  - **Confirm in source** reads the sources of the objects bound to the one holding
    the procedure and reports which of them name it. A miss reads **no explicit
    evidence** and never changes the rebuild action.
  - **Include callers (call chain)** optionally lists the programs that call an
    impacted program, counted separately as needing no rebuild.
  - **Save** and **Open** a rebuild plan, including any source confirmation already
    run.
- **Library Compile Order**: **Save** and **Open** a compile order, a right-click
  menu on each row (open or copy a source, copy names), and **Run action** on the
  members you select.
- **Programs Level Check Analyzer**: **Run action** on the programs selected in
  **Programs to Recompile**.
- **Object Change Impact Analysis**: the **Recompile Order** tab gains row
  selection and the same right-click menu as the results, including **Run action**
  on the steps you select.
- **Object Change Impact Analysis and Programs Level Check Analyzer**: a source
  that is no longer where the object records it is marked in orange, so a rebuild
  is planned around what is there. A chip says so when the check cannot run.
- **Review Authority Failures, All columns**: ask the journal for every column it
  can return, for when you need a field the panel does not list.
- **User Info**: the attribute sections collapse, and stay collapsed while you look
  up other users.
- **Programs Signatures Analyzer** is now listed in the Tools4i view, under Objects
  References, and marked beta there.
- **Data Model Extractor**: how native source is read is now a setting rather than
  a choice on the panel. Both routes give the same result and it falls back on its
  own if one fails.
- **Startup settings.** **Reopen panels on startup** brings back the Tools4i panels
  that were open when VS Code was closed, and **Open the Tools4i view on startup**
  opens the Activity Bar view. Both are off by default, so nothing opens on its own
  unless you ask for it.
  - A restored Navigate tab comes back as the one it was, **Server** or **Local**,
    with its own search criteria.
- **Data Model Editor, Health**: two coverage sub-tabs, **Items with no process**
  and **Items with no diagram**, listing what has not been documented yet. Neither
  counts towards the issue total.
- **Dump Files Viewer**
  - **Parse Data**: read a record buffer as the file's fields instead of as bytes.
    The result says where the layout came from, and marks what could not be read.
  - **File Viewer**: each file the program had open offers a button to browse it,
    in the library the dump names.
- **Navigate Server: a search that cannot be narrowed says so**, and says what
  would narrow it.

### Changed
- **Scan Server Sources**
  - **A search over many libraries starts much sooner.** Working out which members
    to look at is one question now, whatever the number of libraries.
  - **A wide scan looks only at the source files that hold members.**
  - **A very wide search returns what fits** and says the result is incomplete. How
    many lines it carries is a setting.
  - **A library pattern scans every library it matches**, wherever the wildcard
    sits in it.
  - **Fewer trips to the server**, so a wide scan finishes sooner.
- **Scan Local Sources**
  - **A large folder is searched three times faster**, and the hits list in the
    same order on Windows, Linux and macOS.
  - **A source's description is found whatever case its file is named in.**
- **Sources Scan Results**
  - **Opens in the same tab group as the other panels.**
  - **Save and Export** are on a search's right-click menu, acting on that search
    whichever one is showing.
  - **Library priority folds away** and scrolls in its own box, so a scan over many
    libraries still leaves the results in view.
  - **Load is now Open**, matching the other panels.
- **Navigate Server**
  - **Searching by name is much faster.** A name ending in a wildcard is looked up
    by the server. One starting with a wildcard still has to be searched for.
  - **Listing members is faster**, read from the catalog in one question instead
    of asking each source file in turn.
  - **A wildcard on its own covers every library when listing objects**, the
    system's own included. Members and libraries keep to user libraries.
  - **Library**: a pattern behaves the same under all three targets.
  - **Type** accepts a pattern.
  - **Members with no source type are listed**, and open as plain text.
  - **Attribute** is offered only where it applies.
  - **Columns that could not say anything are gone**: Attribute when listing
    members, Type and Last used date when listing libraries.
  - **Canceling a long search** stops the remaining libraries being asked about.
  - **The results table keeps up with a long result.** Only the rows on screen are
    drawn, and a quick filter redraws once you pause typing rather than once a
    letter.
  - **Downloading a library**: the download folder is asked for before the
    library's source members are listed, so you choose before any of the waiting.
- **Navigate Local**
  - **A large project lists in a fraction of the time.** The scan asks each file
    for its entry instead of opening and reading it, and only the rows on screen
    are drawn.
  - **Size replaces Lines**, read straight from the file.
  - **Canceling a scan** stops it at once and says so.
- **The log**
  - **Says where a local search and a project listing spent their time.**
  - **Records what the server was asked to run.**
- **Tools4i Settings: a setting's choices are listed by name** where it gives them
  one.
- **Sources are downloaded with upper-case names**, as the IBM i holds them,
  whichever route downloads them, so a source and its description always find each
  other.
- **Data Model Comparison**
  - **Differences read as work to do.** Each row says what to do in your model, not
    what the two sides look like: **add**, **remove**, **update**. The saved model
    is always the side being brought up to date, whichever mode you compare in.
  - **Re-read the server** is offered only where it does something, which is
    comparing against the server. Library against library always reads afresh.
  - The filters, the exports and the table appear once there is a result to filter.
  - A comparison of two whole libraries keeps up: only the rows on screen are
    drawn, and typing in the search box redraws once you pause rather than once a
    letter.
  - Relationships drawn or confirmed by hand are kept when the other side is read
    from the server, which cannot carry them. The summary says how many were
    skipped.
- **Data Model Dictionary**
  - The three review actions are behind one **Actions** menu and the two export
    buttons behind one **Export**, leaving the search box room to be usable.
  - The table keeps up on a large model: the context menu opens at once and quick
    filters keep pace as you type. The Description column shows its full text on
    hover and in the edit box.
- **Job Info, Call Stack**
  - The library and program of each frame stand out, so the programs read down the
    stack at a glance. A **Hide system frames** tick box leaves only your own
    programs, and the frame numbers keep their real position in the stack.
  - A program's source is looked up in the object's own library first, then the
    library list, and only then the library recorded when the object was compiled.
- **Every Data Model panel now works on the same unsaved copy**: the Extractor,
  Editor, Viewer, Dictionary and Comparison. A change made in one is visible in all
  of them straight away, and **Save changes** or **Discard** from any of them
  commits or drops the lot.
- **Item and relationship views**: **Check on server** is a secondary button in
  both, as an aside rather than the reason the dialog was opened.
- **IBM i names are typed in upper case.** Library, object, member, source-file,
  user and procedure boxes fold what you type, as the server stores it.
- **Objects References**: the beta mark moves from the whole group to the
  individual tools still in beta.
- **Column headings** keep abbreviations in capitals: PTF, IPL, ID, ASP and the rest.
- **Right-click menus act on the selection**, not on the row under the pointer.
  Entries that can only do one thing at a time, such as opening a source or a
  panel, appear only when one row is selected, and the ones that work on many say
  how many.
- **Review Authority Failures**: while a long read is running the panel shows what
  it is reading and for how long, and says that the range, not **Max rows**, is
  what makes it slow.
- **User Info**: the filter sits above the attributes it filters, and only the
  attributes scroll. The user, the related links and the filter stay in view.
- **PTF Status, Review Authority Failures and Journal Viewer**: the results filter
  appears once there are results to filter.
- **Data Model Editor, Health**: **Orphan items** reports connectivity only,
  meaning items no relationship or dependency touches.
- **Navigate Local and Upload Local Project**: uploading proposes the library the
  project folder is associated with, and picking a folder fills the Library field
  with it.
- **Dump Files Viewer and Job Info, Call Stack**: a source opened from either lands
  on the statement the frame records, and says so when that statement is not a line
  of the member.

### Fixed
- **Scan Server Sources: Cancel gives the panel back at once**, however wide the
  search.
- **Downloading a library**: **Open in Navigate Local** opens on the library just
  downloaded.
- **Upload Local Project**: a source-file folder named in lower case uploads
  against the right source file on the server.
- **Data Model Comparison**
  - **Saved model against another model file**: differences read as changes to make
    in your model, the same way as every other mode.
  - **Re-read the server**: the tick box appears where it applies, and hiding it
    works.
  - The library boxes suggest generic example names.
  - An object is compared only on what both models recorded, and the summary says
    how many were compared in part.
- **Data Model Viewer**: a diagram opened from the model, and the list of diagrams
  to choose from, both show the changes still waiting to be saved.
- **Data Model Viewer and Data Model Dictionary**: edits made in either survive a
  save in the Data Model Editor, because all three work on the same unsaved copy.
- **Object Change Impact Analysis**: files built from DDS show their source, so
  **Open Source** and **View data** are offered for them and their sources copy
  along with the programs.
- **Object Change Impact Analysis and Programs Level Check Analyzer**: a source is
  looked for in the object's own library and the library list before the library
  recorded when it was built, so a promoted object opens the copy that exists.
- **Programs Signatures Analyzer**: every signature in the list is read exactly as
  the object holds it.
- **Review Authority Failures**: a **To** date earlier than **From** is reported as
  such, and failures appear in the panel as well as in a notification.
- **Data Model panels**: tooltips keep to what each action does.
- **Navigate Server**: **Add Library to LibL** adds the library, and it stays in
  the library list.
- **Data Model Editor, Health**
  - The tables keep up while you type in a column filter.
  - Selecting a row keeps your place in a long list.
- **Source member dates**: **Last modified** and **Created** show the time the IBM
  i recorded, in its own time zone.
- **Sync Local Project and Run Action on Server**: that same time decides whether a
  member is **newer on the server** than the local copy, and dates a downloaded
  source.
- **Dump Files Viewer, Open source**: asks the program where its source is, and
  opens it straight away.

## [1.2.2] - 2026-08-25

### Added
- **Tools4i view**: tools can be marked as **favourites**. Hover a tool (or focus
  it with the keyboard) and click the star, and it appears in a **Favorites**
  section at the top of the tree, sorted by name. The tool stays listed under its
  own category too, starred there as well, so it never disappears from where you
  are used to finding it, and the star can be cleared from either place. Favourites
  are remembered per user and travel with Settings Sync.

### Fixed
- **Tools4i view**: the sidebar no longer opens itself every time VS Code starts.
  Reopening the category that held the last tool used was dragging the whole
  sidebar into view with it, whether or not it had been open when the window was
  closed. The category now reopens without touching the sidebar.
- **All panels**: a Tools4i panel no longer reappears, empty, when VS Code starts.
  Every panel is a live view over a server connection, so a tab restored from a
  previous session, sometimes one well in the past, could only come back blank. A
  restore is now accepted and the panel closed, leaving the workspace as it was.
- **Message File Editor**: opening a large message file no longer freezes the
  window. A file with tens of thousands of messages was drawn in full, in one go.
  The table now draws at most 500 rows at a time and says how many matched, so the
  search box and the column filters are used to reach the rest. Every message stays
  loaded, so saving and the duplicate-ID check still see the whole file. Sorting a
  column on a file that size also went from roughly three seconds per click to
  under a fifth of a second, with the same ordering as before.
- **Message File Editor**: loading a message file can be **canceled**. It could
  previously sit on "Loading" indefinitely with no way out if the server did not
  answer.
- **Quick filters**: switching them off now stops them narrowing the table in the
  panels that were still applying them, which were **Message File Editor**,
  **Binding Directory Editor**, **Binding Directory Sync**, **Jobs**, **Routines**
  and **Spooled Files**. The filter text was still in effect even though the filter
  row was hidden, so rows stayed filtered out with no visible reason. The text is
  still remembered and comes back when the filters are switched on again. In the
  Binding Directory Editor this also restores drag-reordering, which an invisible
  filter was blocking.
- **Diagnostics**: a server call that never returns is now reported. Until now a
  call was only written to the log once it came back, so a request that hung left
  no trace at all, and the log looked idle precisely when something was stuck.
  Anything still outstanding after five seconds is now logged, and a follow-up line
  records it if it later returns.

### Changed
- **Navigate Server and Navigate Local**: pressing **Find** now shows a progress
  notification naming what is being searched, and the button reads **Searching**
  and is held down until the result comes back. The panel keeps showing the
  previous result while a search runs, so there was nothing to say the click had
  landed and the natural reaction was to press again and queue another round trip.
  The Navigate Server search is also **cancelable** now, which matters for a
  search across every user library.

## [1.2.0] - 2026-08-24

### Added
- **Scan Server Sources and Scan Local Sources**: search terms are now built one at
  a time with an **Add** button and listed as removable chips, instead of a growing
  stack of condition rows. The match operators read as **Matches** and **Does NOT
  match**, and the Options are grouped under captions so combining, matching and
  column range read as three separate decisions.
- **Sources Scan Results**: right-click a result tab for **Load in Scan Sources**,
  which reopens the exact criteria that produced it in Scan Server or Scan Local
  Sources according to where it came from, and **Copy Search Parameters**.
- **Navigate Local, Run Action on Server**: run one of your own Code for IBM i
  Actions against a local source, compiling into the IBM i library the project
  folder is associated with. How the source gets onto the server is a setting: it
  can be uploaded to the matching source file and left there, or staged into a
  scratch source file sized to fit and cleared afterwards. Both run under the
  current session's library list, and neither changes your current library. Also
  available as **Tools4i: Run Action on Local Source** in the command palette.
- **Navigate Local**: compile errors are read from the compiler's own event listing
  and shown in the **Problems** panel against the local file, including errors
  raised inside `/COPY` members, which are prefixed with the copybook name. The
  Action has to specify `OPTION(*EVENTF)`.

### Fixed
- **Navigate Local**: switching **Quick filters** off now stops them narrowing the
  table. Their text was still being applied even though the filter row was hidden,
  so rows stayed filtered out with no visible reason. The filter text is still
  remembered and comes back when they are switched on again.

### Changed
- **Navigate Local**: columns can be **resized** by dragging the header dividers,
  and double-clicking a divider sizes that column to its widest visible value, the
  same as in **Navigate Server**. Description keeps absorbing the leftover width.
- **Navigate Local**: the status bar now shows a one-line **summary of the
  criteria** behind the current result, which matters most once the filter bar is
  folded away.
- **Navigate Server and Navigate Local**: the **Del** key now deletes the selected
  rows, with the same confirmation as the context menu. Both menus already
  advertised the shortcut but nothing was listening for it.
- **Navigate Local**: rows can now be **selected**, with Ctrl or Cmd click to
  toggle and Shift click for a range, the same as in **Navigate Server**. Editing
  the Name, Type or Description in place now needs the row to be the only one
  selected, so a first click selects instead of opening an editor. Right-clicking
  several selected rows offers a batch menu: **Open**, **Copy Name**, **Upload to
  Server** (asking for the target library once) and **Delete** (one confirmation
  for all).
- **Navigate Local**: **Upload to Server** now creates the target source physical
  file when it is missing, sized and encoded as the project recorded it, instead of
  failing. Uploading a source whose type and description have not changed no longer
  costs two extra server commands.
- **Navigate Server**: the **Attribute** column now shows the PDM-style attribute
  for physical files, `PF-SRC` or `PF-DTA`, instead of the bare `PF`. Filtering by
  either the full or the bare attribute still works.

## [1.1.0] - 2026-08-21

### Added
- **File Viewer, Custom fields**: **Open** and **Save** buttons to save a
  field-definition set to a file and load it again later.
- **Source Search**: a **Copy to Library** bulk action for selected members,
  replacing **Copy member**.
- **Data Model**: items now have an editable **Note** field, editable from the
  item's edit form, shown read-only in the Viewer, listed in the Data Model
  Dictionary's "Used by" table, and included in both the Dictionary's and a
  diagram's generated documentation. The Editor's Items table shows a small icon on
  items that have one.
- **Data Model Viewer and Editor**: a shared **Add Items** dialog (single item,
  library and name wildcard search, from a process, or from a saved diagram or
  file) for adding items to a diagram or assigning them to a process. The Editor's
  Processes tab gained an **Add item to process** action that opens it.
- **Data Model Viewer, Show Item Note**: pin an item's Note onto the diagram as a
  read-only note linked to it with a connector line, kept in sync with the item's
  actual Note. An **Add to canvas** shortcut appears next to the Note in the item
  info panel while it isn't shown yet.
- **File Viewer, Custom fields**: **Import from RPG input specs** now also reads
  data structures whose subfields are positioned by overlay rather than by explicit
  From and To columns, and free-format source, in addition to fixed-format specs.

### Changed
- **File Viewer** (from the editor's right-click menu) now resolves the file name
  highlighted in the source and opens that file, instead of always opening the file
  the current member itself belongs to. It still falls back to the current member
  for DDS and SQL sources when nothing is selected.
- **Open Referenced Object** confirms the resolved target after opening it, and
  validates a highlighted local-source name the same way as the IBM i lookup.
- **File Viewer, Custom fields tab**: Refresh, Export and Max rows moved next to
  the retrieved-data grid.

### Fixed
- **Source Search**: source files are now recognized from the database catalog
  rather than guessed from the object's attribute name, so a source file whose
  attribute does not happen to say so is still found.
- **Data Model Extractor**: a view built on another view is now classified as a
  view over a view, instead of a view over a table.
- **Data Model Extractor**: column protection no longer flags every column. It now
  reads the catalog's own record of which columns actually carry a field procedure,
  instead of a flag that answered for all of them.
- **Data Model Editor**: no longer re-opens the last-edited item's dialog on later,
  unrelated actions.
- **Data Model Editor**: "Processes (n)" in the item edit form now shows how many
  processes the item is actually assigned to, instead of the model's total process
  count.
- **File Viewer, Custom fields**: **Import from RPG input specs** is now much more
  robust against real-world source: change-level markers in the sequence-number
  columns, listing line-number prefixes copied from a source browser, length and
  type written with no space between them, comment lines where the marker is glued
  to the asterisk, array subfields (now sized for the whole array instead of one
  element), subfields with no explicit decimals (now defaulting to none instead of
  blank), and a rare case where a fixed-format calculation line was misread as a
  free-format declaration.

## [1.0.0] - 2026-08-18

First public release. Everything below runs from the **Tools4i** view in the
Activity Bar or from the Command Palette, and works against the server.

### Browse and search
- **Navigate Server and Navigate Local**: browse libraries, objects and source
  members with filters by name, type, attribute, description and date. Maintain
  descriptions and source types, rename, copy and delete, and download sources to a
  local project, whether one member, a source file or a whole library.
- **Scan Server Sources and Scan Local Sources**: content search across several
  libraries at once, with target and omit lists and a column range.
- **Sources Scan Results**: results per scan with library priority, per-column
  filters, export, and the option to hide matches that fall on commented-out code.
- **Open Referenced Object Source**: from a name selected in the editor, open its
  source resolved in library-list order, or from the open project.

### Compare, sync and transfer
- **Sync Local Project** and **Sync Server Library**: member-by-member comparison
  and sync in either direction.
- **Upload Local Project**: upload with a preview of what will be created and
  replaced, character-set control, and `*BNDDIR` creation from the binding
  directories the project carries.
- **SavF Manager**: inspect save files and restore everything, a library, a set of
  objects or a single object into the library you choose.

### Editors
- **Binding Directory Editor and Sync**: the whole entry list at once, comparison
  against another binding directory, and a check that every referenced object still
  exists.
- **Message File Editor**: view, add and edit the message descriptions of a
  `*MSGF`.

### Operate
- **Spooled Files Manager** and **Dump Files Viewer**.
- **Jobs Manager**, **Job Info** across ten tabs, **Job Log Viewer**, **Job
  Description Info** and **Message Queue Viewer**, including replying to inquiry
  messages.

### Database
- **File Viewer**: data filtered by a condition and editable, field definitions
  with record positions, dependents, generated RPG data structures, and custom
  fields for program-described files.
- **Journal Entries Viewer**, **Stored Procedures Manager**, **Native Query Info**
  and **Data Area Info**.

### Data model
- **Data Model Extractor**: from the Db2 catalog, from native DDS and SQL sources,
  or from a DDL script.
- **Data Model Editor** and **Data Model Viewer**, with entity-relationship
  diagrams that include logical and multi-format logical files, plus **Data Model
  Dictionary**, personal-data classification with mandatory human review, model
  health checks and **Data Model Comparison**.
- Implied foreign keys: candidates rated by confidence and verified against the
  catalog or against the data itself.

### Object references and impact (beta)
- **Programs Level Check Analyzer**, **Native Query Level Check Analyzer**,
  **Object Change Impact Analysis**, **Procedure Change Impact Analysis**,
  **Library Compile Order** and **Object & Sources**. This group is in beta testing
  and is marked as such in the side bar.

### System, users and safety
- **PTF Status**, **User Info** and **Review Authority Failures**.
- **Protected libraries** and **production protection**, blocking destructive
  changes, uploads, sync writes and editor saves against systems that are not
  development systems.

### Settings and about
- **Tools4i Settings**: every setting the extension contributes in one searchable
  form.
- **About Tools4i**: version, author, license and the Code for IBM i build in use.
- Site-defined column-name patterns for the personal-data scan, kept in your own
  settings.
