---
title: Project Diaries and Reports
caption: Running a job end to end — diary, phone clock, materials, live reports, quotes, invoices and payment
toc: true
processed: true
---

# Project Diaries and Reports

A project is two notes. The **diary** (`type: project`) is where you write what happened: dated
headings, prose, checklists, time and materials. The **reports** note (`type: reports`) is a live
view of that diary: hours, timelines and money. Quotes and invoices are generated from the diary,
and each invoice writes a marker back into it as its own receipt.

One rule covers most of what follows: **the diary is what gets billed.** The phone's clock, the
journals and the reports all help you get the diary right or show you what's in it.

This page is the whole path. [[docs:plugins/hledger/INVOICING.md]] has the settings and every
invoice option, [[docs:CODEBLOCKS.md]] each block, [[docs:dev/dev-billing-milestones.md]] the inside.

## The routine

**On the job (phone, no network needed)**
1. Clock in when you start: `work:acme`. Clock out when you stop, and say what you did.
2. Clock the drive too: `work:drive`.
3. Bought something? Add it in hledger-web.

**At the desk, once a day or so**
1. Sync the `mobile` notebook, so the phone's entries are on this machine.
2. Open the project's diary, choose **[+] → Today**, and log the hours in a `timedot` block.
3. Add materials you're billing on to a `csv materials` block.
4. Look at the checks badge: it names clocked days you haven't logged.

**When it's time to bill**
1. Open the reports note and click **🧾 Invoice**.
2. Set **Bill through**, read any ⛔ or ⚠ line, and **Generate**.
3. **🖨️ Print** it to PDF and send it.

**When you're paid:** open the invoice, click **✅ Mark Paid** and give the date.

## Starting a project

Click **[+]** on any project's header, or use an `add` block containing `org new-project`. It asks
for the client, the project and the rate, and creates the client contact, the diary, the reports
note and the folder settings:

```
projects/Acme/
  Shed/
    Shed.md            the diary
    Shed-reports.md    the reports note
    journals/          generated, never edited by hand
  quotes/  invoices/   shared by all of Acme's projects
```

The diary's frontmatter holds the terms:

```yaml
project: Acme:Shed          # client:project, the account name in the books
rate: 30
rate_unit: hour             # or day
billing_type: cash          # or t&m, which adds HST
client: "contacts:Acme.md"
clock: work:acme            # the phone clock's account for this job
clock_from: 2027-01-01      # ignore anything clocked before this day
```

A value containing a colon followed by a space needs quotes around it, or the whole block stops
being read properly.

## The diary

- One heading per day: `## 2027-01-04`. **[+] → Today** adds it for you, above `> TODAY:`.
- Checklists (`- [ ]`, `- [x]`) show up in quotes under their milestone. Other prose stays private.
- Nothing is removed from a diary. It only grows.

## Time

````markdown
## 2027-01-04
```timedot
wall  6.5; framing
wall  1; cleanup
```
````

The name, **two spaces**, the hours, then `;` and the description that goes on the invoice. Round
as you bill, usually to the quarter hour. Hours alone (`6.5; framing`) work too.

**Edit time through the block's own editor, not the full-note editor.** Saving the block rebuilds
the journals that date-based invoices are made from; a full-note edit doesn't yet. If they fall out
of step, the invoice dialog tells you, and saving any timedot block fixes it.

Rate went up? Put `> RATE: 35` on its own line where the change starts.

## Clocking on the phone

`t` keeps the clock, from the command line or the home-screen button. Entries go to a file in the
`mobile` notebook, which syncs itself when there's a network. The phone never needs one to record.

**Name accounts by client:** `work:acme`. **Two jobs for one client** need one more level,
`work:acme:shed` and `work:acme:deck`: otherwise nothing can tell whose hours they are. Give each
project's `clock:` its own account.

**The clock proposes, the diary decides.** Clocked time is never billed by itself. The
`project-clock-unlogged` check compares the two for projects that have a `clock:`, and lists the
days where the clock has more than half an hour that the diary doesn't:

> 2027-01-05: clock 4.5 h, diary 0 h

Log the day, or leave it if it wasn't billable. A stretch over 12 hours is treated as a forgotten
clock-out: it's named, but not counted. The last line says how recent the clock data is. If that's
an old date, sync first.

**Work with no project** is the other gap. Put this on the dashboard above your projects, and
`project-clock-unclaimed` lists every clocked `work:` account that isn't some project's `clock:`,
a new client's first day for example:

```yaml
clock: work                 # everything under it must belong to a project
clock_ignore: work:drive    # except these
```

**Dots** are for the small things you log after the fact: an errand, a phone call, a dog walk. The
second row of the home-screen button's list goes over to them. It opens there next time too, with a
blue icon, until you tap the clock's row. They're kept in their own file beside
the clock's, so logging one doesn't clock you out, and the clock check doesn't count them. Name the
ones you log often in `~/.task/config/timelog.rc`, and each becomes one tap:

```
timelog.dot-alias.dog = home:dog-walk 20m
```

**Driving** is worth clocking even when you don't bill it: `work:drive` keeps it beside the paid
hours, so you can see what a job really took. `t b work` totals every `work:` account. For a tax
claim you also need kilometres, which a clock can't give you: put them in the clock-out comment.

## Materials

````markdown
```csv materials
bolts,1,16.18,Hardware Co,=B1*C1,
```
````

Item, quantity, unit cost, supplier, total. The invoice adds HST to materials. A purchase entered on
the phone goes into your own books; it isn't billed until it's also in the diary like this.

## Markers

| Marker | Means | Who writes it |
|---|---|---|
| `> TODAY:` | done above, planned below | the template; leave it bare |
| `> RATE: 35` | new rate from here on | you |
| `> MILESTONE: Walls up` | the work above it finished this phase | you, after the work |
| `> INVOICED: INV-2027-001  2027-01-15  $450.00 cash  thru 2027-01-12` | billed up to the `thru` day | the invoice |
| `> CLOSED:` | the job is over | you |

Markers go at the end of what they describe, not the start.

## The reports note

The **Timeline** block's selector sets the period for the page: everything, since the last invoice,
or up to a marker. The time and `hl` blocks that name the diary as their `source:` follow it.

- "Receivable" grows as you log work, not when you invoice, so it includes work not billed yet.
- In your own `hl` queries, quote account names that contain spaces:
  `bal "Assets:AR:Acme:Garden shed"`.

## Quotes and invoices

- A **quote** can cover planned work (below `> TODAY:`), the whole job, or up to a milestone.
- An **invoice** covers logged work since the last one, up to **Bill through**. It won't generate
  when something is wrong, and says what.
- **Doing one over:** delete the invoice note **and** its `> INVOICED:` line in the diary, then
  generate again. Delete only the note and that period stays closed.

## Getting strict from a date

Old records are rarely complete, and don't have to be. Pick a day (January 1 matches the tax year)
and treat everything before it as history:

1. Give every active project a `clock:` and `clock_from:` with that date.
2. Mark every paid invoice paid, so that what's left is really owed to you.
3. Set old projects to `status: closed`.
4. From that day: clock everything, log the diary within a day or two, and leave no check unread.

## Troubleshooting

- **"Nothing to bill":** the last `> INVOICED:` line's `thru` date already covers the work, or the
  work isn't in a `timedot` block.
- **"The diary has 8 h but the journal has none":** save any timedot block in the diary.
- **A day's work never shows up:** it's dated on or before the last `thru` day. Correct the
  marker or the date.
- **The reports page is missing labour:** the project's journal doesn't include it. The
  `project-journal-includes` check gives the line to add.
- **The Summary table is empty:** known. It reads the notebook's main journal, not the project's.
- **The clock check is quiet but shouldn't be:** the note has no `clock:`, the day is before
  `clock_from:`, or `mobile` hasn't synced.
