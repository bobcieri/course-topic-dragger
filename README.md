# Course Planner

A small web app for planning a course. Each lecture date is a row with a title and any columns you add. Topics are cards you drag between lectures; each topic holds whatever fields you set up (for example "Kardong reading", "Liem reading", links, notes). A topic can be split across several lectures, and topics, tags and rows can be color-coded. When you're done, export the columns you choose as an Excel, PDF or CSV syllabus table.

- **Your data stays with you.** Each course is one `.cplan` file (plain JSON) that you keep wherever you like, such as a Dropbox folder. Nothing is uploaded anywhere, and the GitHub site holds only the app's code.
- **Works on Mac and Windows** in any modern browser. Chrome and Edge get the extras: saving straight back to the same file, a recent-files list, autosave, and opening a course by double-clicking its `.cplan` file.
- **No build step, no server.** It's plain HTML, CSS and JavaScript. The libraries it uses are bundled in `lib/`, so it also works offline.

---

## 1. Put it on GitHub Pages

1. On github.com, click **New repository**. Name it, for example, `course-planner`.
   - To host the site for free, the repo must be **Public** (GitHub Pages from a private repo needs a paid plan). That's fine here: the repo only contains the app, never your course files.
2. Upload the files:
   - **In the browser:** open the new repo, click **Add file → Upload files**, drag in *everything in this folder*, including the `icons`, `lib` and `examples` folders and the hidden `.nojekyll` file, then click **Commit changes**.
     (On a Mac, press **Cmd+Shift+.** in Finder to show hidden files like `.nojekyll`. It's optional but recommended.)
   - **Or with git** (run in this folder):
     ```bash
     git init
     git add .
     git commit -m "Course planner"
     git branch -M main
     git remote add origin https://github.com/YOUR-USERNAME/course-planner.git
     git push -u origin main
     ```
3. In the repo, go to **Settings → Pages**. Under **Build and deployment**, set **Source: Deploy from a branch**, **Branch: `main`**, folder **`/ (root)`**, then click **Save**.
4. After a minute or two the site is live at:
   `https://YOUR-USERNAME.github.io/course-planner/`

Share that link with anyone. They each use the same app with their own files.

## 2. Install it as an app (Chrome or Edge, for double-click opening)

1. Open your GitHub Pages link in **Chrome** or **Edge**.
2. Click the **Install** icon at the right end of the address bar. In Chrome you can also use **⋮ → Cast, save and share → Install page as app**; in Edge, **… → Apps → Install this site as an app**.
3. Course Planner now has its own window and icon in your Dock, Applications folder or Start menu.

**Double-click opening.** Once installed, the app registers itself for `.cplan` files.
- The first time you open a `.cplan` file, you may need to choose the app: on a **Mac**, right-click the file, choose **Open With → Course Planner**, or use **Get Info → Open with → Change All…**. On **Windows**, right-click, choose **Open with → Choose another app → Course Planner**, and tick **Always**.
- The browser asks once whether Course Planner may open `.cplan` files. Choose **Allow**.
- From then on, double-clicking any course file opens it, each course in its own window.

Safari and Firefox can run the app but not install it this way. See [Browser support](#browser-support).

## 3. Everyday use

### Files and folders
Keep the course files together, for example:

```
Dropbox/Teaching/Course Planner/
  EEB70_sp27.cplan
  EEB70_sp28.cplan
  EEB110_fa27.cplan
  _template_EEB70.cplan      ← optional: topics and columns, no dates
```

- **Open…** (Ctrl/Cmd+O) opens a course. You can also drag a `.cplan` file onto the window, or pick one from **Recent**.
- **Save** (Ctrl/Cmd+S) writes back to the same file in Chrome/Edge. In Safari/Firefox it downloads a new copy; move that into your folder, replacing the old one.
- **Save as…** (Ctrl/Cmd+Shift+S) saves under a new name or in a new place.
- **Autosave** (Chrome/Edge) saves to the file a moment after each change.
- The status line under the course name shows **Saved** or **Unsaved changes**. If you close the window with unsaved changes, the browser warns you. If it closes anyway, the next start screen offers to **Restore** them.

> **Dropbox tip:** don't edit the same course on two computers at the same time, or Dropbox will make a "conflicted copy". Save, let Dropbox sync, then switch computers.

### A new term or a new course
Click **New course…**, type the course code, and choose:
- **This course**, which keeps the topic library, readings and custom columns but clears the lecture dates (all topics go back to the library), or
- **Blank**.

Then choose where to save the new file. A typical new term: open last year's file → **New course…** → **Import dates** → drag topics onto the new lectures.

### Lecture dates
**Import dates** offers two options:
- **From a calendar file (.ics).** Type the text that's in every lecture's name (e.g. `EEB70_sp27`), and only matching events are kept. Repeating series, cancelled sessions and moved lectures are handled. Dates already in the schedule are unticked, so importing again after the calendar changes won't create duplicates. To get the file:
  - **Outlook on the web** (Mac or PC): Settings → Calendar → Shared calendars → *Publish a calendar* → choose the calendar and "Can view all details" → open the **ICS** link and your browser downloads the file.
  - **Outlook for Windows (classic):** File → Save Calendar → pick a date range covering the term and set Detail to *Full details*.
  - **Google Calendar:** Settings → Import & export → Export. **Apple Calendar:** File → Export.
- **Weekly pattern.** Enter the first day, last day, meeting days and times. Delete holidays afterwards.

**Reorder lectures:** drag the handle (⋮⋮) next to a lecture's number to move that lecture's title, topics and column values to another date. The dates, times and locations stay in place, and the lectures in between shift by one. Undo reverses it.

**Lock a date:** click the lock button at the right end of a lecture row (e.g. for an exam). A locked lecture shows a lock instead of a drag handle and stays on its date when you move other lectures; they flow around it. Click again to unlock.

**No number:** click the **#** button at the right end of a row to leave that date out of the lecture numbering, e.g. for an exam. Lecture numbers always follow date order and skip breaks and unnumbered dates, so the lectures around them number straight through (…6, 7, –, 8…). An unnumbered lecture can still hold topics; combine it with the lock to keep an exam fixed on its date.

**Breaks and non-class days:** **+ Break** adds a placeholder row such as Spring break, a holiday or a reading day. Breaks are always locked, get no lecture number (numbering skips them), hold no topics, and appear in the export with a grey fill. For a week-long break, add one row with the dates in its name, or one row per class day. The weekly-pattern import skips dates that already have a break.

You can also add lectures one at a time with **+ Lecture**. Click a date or title to edit it. **×** deletes a lecture, and its topics go back to the library.

### Topic filter
If you have a Tag/select topic field (e.g. **Type** with Anatomy, Concept, Embryology…), the bar under the Schedule | Calendar tabs lets you filter by it. Choose the field under **Show topics by**; each of its values becomes a toggle in its color (plus **No type** for topics without a value). Switch values off to hide those topics in the schedule, the calendar and the Topics panel. Each lecture shows "+N hidden" so nothing disappears silently, and **Show all** brings everything back. The filter is saved with the course file. **Export** offers "Apply the topic filter" so a syllabus can leave out hidden topics too, or untick it to export everything.

### Calendar view
The **Calendar** tab (next to **Schedule**) shows month grids for the whole term: each lecture's number, title and time on its day, in its row color, with breaks striped and locked lectures marked. Tick **Show topics** to list each lecture's topics in their colors. Click a lecture to jump to its row in the schedule. The calendar is for viewing; make changes on the Schedule tab.

### Topics
- Add topics in the right-hand panel. Paste several lines to add several topics at once.
- **Drag** cards onto a lecture, between lectures, or back to the library. This works on touchscreens too: press and hold briefly.
- **Click** a card to open its panel: name, color, lecture, and all of its fields.
- **Color:** pick one of ten colors in the topic panel. It shows on the card.
- **Unassigned | All topics:** the switch at the top of the Topics panel. *Unassigned* lists topics not yet on any lecture; drag them onto a date, or drag a card back here to unassign it. *All topics* lists every topic A–Z with where it's used ("Lectures 3, 7"). Dragging a topic from the All list onto a lecture **adds it to that date** and keeps its other dates: it becomes another linked part, or simply gets placed if it wasn't used anywhere yet. To *move* a topic instead, drag its card from the lecture it's on.
- **Search** highlights matching topics in the schedule and filters the library (all topics when *All topics* is on).
- **Undo:** the Undo button or Ctrl/Cmd+Z (when you're not typing in a field).

### One topic across several lectures (parts)
Each card is one *part* of a topic, so drag and drop still works normally.
- In the topic panel, click **Split across lectures** (later, **+ Add a part**). The new part appears in the topic library, ready to drag. Or **hold Alt/Option while dragging** a card onto another lecture to drop a new part there.
- Parts show as "Natural selection (1/2)", "(2/2)", numbered by lecture date.
- **All parts share the topic's fields** (readings, links, notes, color). Edit once, and every part updates.
- Each part can have its own **note**, for example "pp. 41–55" and "pp. 56–70". The note shows on that card and in the export's "Part notes" column.
- **Merge parts** joins them back into one (keeping the earliest lecture). **×** next to a part removes just that part.
- **Duplicate topic** makes an independent copy instead, with its own fields.

### View: show or hide columns
**View** lets you show or hide any schedule column except #: Week, Date, Day, Time, Title, Location, your own columns, and Topics. **Compact rows** tightens the spacing and shows only topic names on the cards, so more lectures fit on screen. **Wrap text** lets the Title and text columns wrap onto several lines instead of cutting off (press Enter to finish editing a cell).

**Column widths:** drag the right edge of any column header to resize that column; double-click the edge to reset it, or use **Reset all column widths** under View.

View settings (hidden columns, compact rows, wrapping and widths) are saved with each course file and don't affect the export.

On wider screens the **Topics panel stays in view** as you scroll down the schedule, so you can add topics or drag them onto any lecture without scrolling back up. Time and Location can be edited right in the table.

### Columns & fields
**Columns & fields** (in the header, or "+ Add or edit fields" in any topic panel) works like Notion properties, for lecture columns (shown in the schedule) and topic fields (shown in the topic panel).
- **Add** as many as you need, and **rename**, **reorder** (↑ ↓) or **remove** them. This includes the starting topic fields, so you can, for example, rename "Textbook reading" to "Kardong reading" and add a "Liem reading".
- **Types:** Text, Long text, Links (one per line, clickable), Tag/select, Number, Checkbox, Date, Single link.
- **Show on topic cards:** tick this on any topic field to show its value under the topic name on the cards.
- **Tag colors:** for a Tag/select column, give each option a color, like in Notion. Options you've already typed in are listed automatically.
- **Color rows by:** pick a lecture tag column (e.g. "Session" with Exam = red, Review = yellow) to tint whole rows.

### Export
**Export** lets you tick the columns you want and preview the table, then:
- **Excel (.xlsx)**, **PDF** (landscape or portrait, with a title) or **CSV**, or
- **Copy table**, which you can paste into Word, Google Docs or Excel.

Each row is one lecture. Topic fields, such as each topic's reading, are listed one line per topic within the lecture's row, in the same order as the Topics column (a dash marks a topic with nothing in that field). "Part notes" lists the notes of split topics.
**Use row and tag colors** keeps row tints and tag colors as cell fills in Excel and PDF; untick it for a plain black-and-white table. (Topic card colors stay on screen; a cell holding several topics can't take several colors.) Your choices are remembered.

## Browser support

| | Chrome / Edge | Safari / Firefox |
|---|---|---|
| Plan, drag and drop, export | ✓ | ✓ |
| Save back to the same file | ✓ | Downloads a new copy |
| Autosave to file, Recent list | ✓ | – |
| Install as app, double-click `.cplan` | ✓ | – |

## 4. Changing the code

Everything lives in a few files:

```
index.html              the whole app: layout, styles and script
manifest.webmanifest    app name, icons and the .cplan file type (for installing)
sw.js                   service worker: offline use and caching
icons/                  app icons
lib/                    bundled libraries (SortableJS, xlsx-js-style, jsPDF, jsPDF-AutoTable)
examples/               DEMO_101_example.cplan, a sample course to try
.nojekyll               tells GitHub Pages to serve files as-is
```

Inside `index.html`, the script is split into sections marked with comments: `data layer`, `render`, `events`, `topic drawer` (parts, colors, duplicate), `columns dialog`, `calendar import`, `export`, `files`, `recent files`, `start screen`, `new course`.

**Try changes on your computer before pushing.** Some features need a web address rather than a double-clicked file, so run a tiny local server in the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

**Publish a change:** commit and push (or upload the changed file on github.com). GitHub Pages updates within a minute or two. If you changed anything listed in `SHELL` in `sw.js`, also bump `VERSION` there (e.g. `course-planner-v2`) so installed apps pick it up. A normal reload usually shows the new version, since the app checks the network first.

**Keep old files working.** Course files carry a `"version"` number. If you change the file format, have `load()` in `index.html` upgrade older versions rather than rejecting them.

### The `.cplan` file format
Plain JSON, so you can also read or edit it with code (Python, R…). Version 2:

```json
{
  "app": "course-planner",
  "version": 2,
  "savedAt": "2027-01-05T15:00:00.000Z",
  "course": "EEB70_sp27",
  "rowColorBy": "ptype",
  "hidden": ["day", "loc"],
  "compact": false,
  "wrap": true,
  "widths": { "title": 260, "topics": 320 },
  "lprops": [
    { "id": "ptype", "name": "Session", "type": "select",
      "opts": ["Lecture", "Exam"], "colors": { "Exam": "red" } }
  ],
  "tprops": [
    { "id": "text", "name": "Kardong reading", "type": "text", "card": true },
    { "id": "f1", "name": "Liem reading", "type": "text" },
    { "id": "links", "name": "Links", "type": "links" }
  ],
  "lectures": [
    { "id": "l1", "date": "2027-01-12", "start": "09:30", "end": "10:45", "loc": "Room 100",
      "title": "Course introduction", "props": { "ptype": "Lecture" } }
  ],
  "topics": [
    { "id": "t1", "name": "Natural selection", "color": "orange",
      "props": { "text": "Ch. 3", "f1": "Ch. 5", "links": "https://example.org" },
      "parts": [
        { "id": "a", "lectureId": "l1", "order": 1024, "note": "pp. 41–55" },
        { "id": "b", "lectureId": null, "order": 2048, "note": "pp. 56–70" }
      ] }
  ]
}
```

- `hidden` lists the schedule columns hidden under View (`wk`, `date`, `day`, `time`, `title`, `loc`, `topics`, or `lp:<column id>`); `compact` and `wrap` are the View layout options; `filter` holds the topic filter (`{"field": "<topic field id>", "hide": ["Embryology"]}`, where `""` means topics with no value); `widths` holds column widths in pixels, keyed the same way.
- A lecture with `"locked": true` stays on its date when others are reordered; `"kind": "break"` marks a break row (always locked, no number, no topics); `"nonum": true` leaves a lecture out of the numbering.
- Every topic has at least one part. A part with `lectureId: null` is in the topic library.
- `order` sets the order of cards within a lecture: lower comes first.
- Field values live in each topic's or lecture's `props`, keyed by the field's `id` (renaming a field keeps its id, so values stay put).
- Field `type` is one of `text`, `longtext`, `links`, `select`, `number`, `checkbox`, `date`, `url`.
- Colors are one of `grey`, `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `purple`, `pink`, `brown`.
- **Older files:** version 1 files (from the first release) are upgraded automatically when opened, and saved as version 2 the next time you save.

## Troubleshooting

- **No Install icon:** make sure you're on the `https://…github.io/…` address, not a file opened from your disk, and using Chrome or Edge.
- **Double-click opens a text editor:** set the default app for `.cplan` files to Course Planner (see section 2).
- **"The browser needs your OK to save to this file":** Chrome/Edge ask once per file per session. Click Save and choose **Allow** (or **Allow on every visit**).
- **Export button does nothing:** check that the `lib/` folder was uploaded to GitHub.

## Licenses

The bundled libraries keep their own licenses (MIT for SortableJS, jsPDF and jsPDF-AutoTable; Apache 2.0 for xlsx-js-style, a styling-enabled fork of SheetJS); see `lib/THIRD-PARTY-LICENSES.txt`. To let others reuse your copy, add a license of your own to the repo, for example via **Add file → Create new file → `LICENSE`** on GitHub, which offers templates.
