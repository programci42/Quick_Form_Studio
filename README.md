# Quick Form Studio

**A single‑file, in‑browser visual form designer that exports working desktop & web apps in 5 languages.**

Design a form with drag‑and‑drop in a Visual Studio–like UI, then download it as
**C#, VB.NET, C++, Python, or HTML5** — with data binding and CRUD already wired up.
The generated C#/VB apps run **without a compiler install**, thanks to the bundled
`Quick_Program.exe` runtime host.

![single file](https://img.shields.io/badge/single--file-HTML-blue)
![dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![exports](https://img.shields.io/badge/exports-C%23%20%7C%20VB.NET%20%7C%20C%2B%2B%20%7C%20Python%20%7C%20HTML5-orange)
![i18n](https://img.shields.io/badge/UI-9%20languages-purple)

> No install, no internet, no external libraries. Just open `QuickFormStudio.html`
> in a browser. (`Quick_Program.exe` is embedded as base64 inside the HTML and is
> auto‑packaged into C#/VB downloads.)

<!-- Add a screenshot/GIF of the designer here for the best GitHub first impression. -->

---

## Table of contents
- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [The interface](#the-interface)
- [Designing a form](#designing-a-form)
- [Data binding & CRUD](#data-binding--crud)
- [Table (DataGridView) styles](#table-datagridview-styles)
- [Export targets](#export-targets)
- [Running the generated app](#running-the-generated-app)
- [Quick_Program.exe (the host)](#quick_programexe-the-host)
- [How it works](#how-it-works)
- [UI languages](#ui-languages)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Requirements](#requirements)
- [Limitations](#limitations)
- [Project structure](#project-structure)
- [License](#license)

---

## What it does

- **Visual design:** drag‑and‑drop Button, TextBox, Label, ComboBox, CheckBox,
  RadioButton, ListBox, DataGridView, PictureBox, Panel and GroupBox onto the form;
  move and resize with the mouse.
- **Smart alignment guides**, **docking**, **z‑order** (bring to front / send to back),
  **Label AutoSize**, and a per‑control properties panel.
- **Data binding + CRUD:** records are added / updated / deleted automatically using a
  *control‑name = column‑name* convention; every grid gets an automatic `id` column;
  data is persisted.
- **Excel‑like table styles.**
- **Code generation for 5 languages:** C#, VB.NET, C++ (Win32), Python (Tkinter), HTML5.
- **9‑language UI** (English by default).

---

## Quick start

1. Open `QuickFormStudio.html` in any modern browser (double‑click it).
2. Pick the UI language from the top bar (optional).
3. Drag controls from the left onto the form and edit their properties on the right.
4. Click **Preview C#** to see the generated code (syntax‑highlighted).
5. Click **DOWNLOAD DESIGN** → choose a language → the file(s) download.
6. Run the generated app (see [Running the generated app](#running-the-generated-app)).

---

## The interface

A three‑column, Visual Studio–style layout:

| Pane | Contents |
|------|----------|
| **Left — Toolbox** | Controls to drag onto the form |
| **Center — Form** | The design surface (title bar + grid) |
| **Right — Properties** | Properties of the selected control / form |

> Property names (`Name`, `Text`, `Left`, `Top`, `Width`, `Height`, `Dock`,
> `BackColor`, `AutoSize`, `Checked`, `Items`) are the technical WinForms names and
> stay in English in every UI language.

---

## Designing a form

- **Add:** drag a control from the toolbox onto the form.
- **Move:** drag the control. As it nears other controls or the form edges it snaps
  with **pink alignment guides** (5‑px grid).
- **Resize:** drag the handle at the bottom‑right corner of the selected control.
- **Dock:** set `Dock = Top/Bottom/Left/Right/Fill` to pin a control to an edge.
- **Z‑order:** use the `⤓ Back · ▽ · △ · ⤒ Front` buttons at the top of the
  properties panel.
- **AutoSize (Label):** when on, the label sizes itself to its content.
- **Delete:** select a control and press `Delete`, or use the **Delete Control** button.
- **Form properties:** click an empty area (with nothing selected) to edit the form’s
  `Name`, `Text` (title), `Width`, `Height` and `BackColor`.

---

## Data binding & CRUD

Persistence works through a simple **naming convention** (convention over configuration):

1. **id column:** every DataGridView’s **first column is an automatic `id`** (locked,
   auto‑increment). Update and delete operate by `id`. Controls don’t need an id field.
2. **Binding:** if a control’s **`Name`** equals a grid **column name**, that control is
   bound to that column. (Turkish characters are normalized to ASCII: `Şehir` ↔ `Sehir`.)
   The properties panel shows a **● Bound column** / **○ not matched** indicator, and the
   column editor shows which control each column is bound to.
3. **Buttons (by their text):**
   - `Ekle` / `Kaydet` (Add / Save) → **insert** a new record
   - `Güncelle` (Update) → **update** the selected row (by id)
   - `Sil` (Delete) → **delete** the selected row (by id)
   - Clicking a grid row **fills** the bound controls with that record’s values.
4. **Persistence (automatic):**
   - C# / VB → `<FormName>_data.xml` (`DataTable.WriteXml/ReadXml`)
   - HTML5 → browser `localStorage`
   - Python → `<FormName>_data.json`

> Button text matching is keyword‑based and language‑agnostic for the keywords above;
> rename a button’s **Text** to wire it to an action.

**Column editor:** edit each column’s **name** and **width**, reorder with `▲▼`, add or
remove columns (the `id` column is locked).

---

## Table (DataGridView) styles

Pick a **Table Style** in the properties panel — Excel‑like presets:
`None`, `Blue (light)`, `Green`, `Orange`, `Gray striped`, `Dark`.
Header color, alternating‑row color and gridlines are applied automatically — both in
the live preview and in the generated code.

---

## Export targets

The **DOWNLOAD DESIGN** button opens a picker:

| Option | Output | How it runs |
|--------|--------|-------------|
| **C#** | `Quick_Program.exe` + `program.cs` (zip) | Host compiles at runtime |
| **VB.NET** | `Quick_Program.exe` + `program.vb` (zip) | Host compiles at runtime |
| **C++** | single `.cpp` (Win32 API) | Compile with MSVC (UI only) |
| **Python** | single `.py` (Tkinter) | `python file.py` |
| **HTML5** | single `.html` | Open in a browser, `localStorage` |

For C#/VB, the generated code file is packaged together with the embedded
`Quick_Program.exe` using a tiny dependency‑free ZIP writer in pure JavaScript.

---

## Running the generated app

### C# / VB.NET
1. Extract the downloaded zip to a folder (`Quick_Program.exe` + `program.cs`/`program.vb`).
2. Run `Quick_Program.exe`. The host **compiles the code file at runtime** and opens the form.
3. Records are saved next to the exe in `<FormName>_data.xml`.

### Python
```bash
python KisiForm.py
```
Requires Python 3 with Tkinter (bundled in most installs). Records go to
`KisiForm_data.json`.

### HTML5
Open the `.html` file in a browser. CRUD operations are stored in `localStorage`
(persistent per browser).

### C++ (Win32)
With MSVC (Developer Command Prompt):
```bat
cl /utf-8 /EHsc KisiForm.cpp user32.lib gdi32.lib comctl32.lib
```
> The C++ output generates the **UI only** (controls, grid columns, header style); it
> does not include the CRUD/data layer.

---

## Quick_Program.exe (the host)

A small runner that executes C#/VB output **without a separate build step**.

- On launch it looks for `program.cs` (preferred) or `program.vb` next to itself.
- It compiles the code **in memory** with the .NET Framework **CodeDOM** compiler
  (no NuGet packages required).
- Entry point: a `static void Main()` (calling `Application.Run(...)`) **or** the first
  parameterless `Form`‑derived class.
- On a compile error it shows a dialog with line/column details.

**C# version limit:** the runtime compiler is in‑box **C# 5**. When writing code by hand,
avoid **C# 6+** features such as string interpolation (`$"..."`) and pattern matching
(`is X x`). (Code produced by Quick Form Studio already respects this.)

**Extra DLL references** (manual): add `//#r "System.Data.SQLite.dll"` (C#) /
`'#r "..."` (VB) at the top of the code file. Default references include System,
System.Core, System.Data (+DataSetExtensions), System.Xml(.Linq), System.Drawing,
System.Windows.Forms, System.Configuration, Microsoft.CSharp and Microsoft.VisualBasic.
Because `System.Data` is referenced, `System.Data.SqlClient` (SQL Server) and
`System.Data.OleDb` can be used directly.

**Building the host from source** (developers only):
```powershell
& "C:\Program Files\Microsoft Visual Studio\18\Community\MSBuild\Current\Bin\MSBuild.exe" Quick_Program.csproj /p:Configuration=Debug
```
Output: `bin\Debug\Quick_Program.exe`. If the host code changes, re‑embed its base64
into `QuickFormStudio.html`.

---

## How it works

- **One file, fully offline.** The entire designer — UI, code generators, ZIP writer
  and the host binary — lives inside `QuickFormStudio.html`.
- **Embedded host.** `Quick_Program.exe` is stored as base64 in the HTML. On a C#/VB
  download, JavaScript decodes it and writes a real ZIP (stored/uncompressed, with
  CRC‑32) containing the exe and the generated `program.cs`/`program.vb`.
- **Runtime compilation.** Instead of shipping a compiled binary per design, the host
  compiles the human‑readable code file with CodeDOM each time it starts — so users can
  open and tweak the generated code and just re‑run the exe.

---

## UI languages

Choose from 9 languages in the top bar: **English (default)**, Türkçe, Français,
Italiano, Español, Русский, العربية (RTL), 中文, 日本語. The choice is remembered in
the browser. Only the interface is translated; WinForms property names stay in English.

---

## Keyboard shortcuts

| Key | Action |
|-----|--------|
| `Delete` | Delete the selected control |
| (while dragging) | Smart alignment + snap to 5‑px grid |

---

## Requirements

- **Quick Form Studio (designer):** a modern browser. Nothing else.
- **C#/VB output:** Windows + **.NET Framework 4.7.2+** (for `Quick_Program.exe`).
- **Python output:** Python 3 + Tkinter.
- **HTML5 output:** any browser.
- **C++ output:** MSVC (Visual Studio C++ build tools).

---

## Limitations

- C#/VB output is limited to **C# 5 / classic VB** syntax (the host uses the in‑box compiler).
- C++ output generates the **UI only** (no CRUD).
- Persistence is local (an XML/JSON file or `localStorage`); no external database server
  (SQL Server, SQLite, …) is wired up by default — it can be added manually on the C#/VB side.
- Binding targets a single DataGridView (the first grid on the form).

---

## Project structure

```
Quick_Program/
├─ QuickFormStudio.html     # The designer — open this in a browser
├─ Quick_Program.exe        # Runtime host for C#/VB output (also embedded in the HTML)
├─ Quick_Program.csproj     # Host source project (developers)
├─ Launcher.cs              # Host entry point
├─ ScriptRunner.cs          # CodeDOM runtime compilation
└─ README.md
```

---

## License

No license file is included yet. Add one (e.g. **MIT**) before publishing if you want
others to reuse it.
