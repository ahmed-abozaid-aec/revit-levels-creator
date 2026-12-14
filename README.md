# Levels Creator

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![Revit API](https://img.shields.io/badge/Revit%20API-2024-186BFF?style=flat-square)
![TaskDialog](https://img.shields.io/badge/UI-TaskDialog-5C2D91?style=flat-square)
![One Undo](https://img.shields.io/badge/undo-one%20step-217346?style=flat-square)

Creates 100 Levels, a Floor Plan for each and a Sheet with that plan centred on it, in one Revit command.

*Individual project. KAITECH Revit API course assignment. Shown in Revit 2024.*

![One command in Revit: 100 Levels, Floor Plans and Sheets, then the summary](evidence/screenshots/levels-demo.gif)

**[▶ Watch the 3-minute walkthrough on YouTube](https://youtu.be/4YPIcsDxfbY)**: the first run, the names, the sheets, the 3D stack, a second run with duplicates (Continue and Stop) and the single Undo.

**[Read the full case study](https://ahmed20abozaid24-sudo.github.io/levels-creator/)** on the portfolio website.

*Short version: [24-second demo clip](evidence/demo/levels-demo.mp4).*

## The problem

Setting up a tall project means creating every Level, its Floor Plan and its Sheet by hand, then naming and numbering them all. It is slow, and names, heights and sheet numbers easily drift out of step.

## What it does

- Creates **100 Levels from 0 to 297 m, 3 m apart**.
- Creates **one Floor Plan per Level**, with the same name as the Level.
- Creates **one Sheet per Floor Plan**, numbered `LVL-1` to `LVL-100`, and places the plan in the centre of the title block.
- Checks for existing Levels and Floor Plans with the same names **before changing anything**, and asks to continue with the missing items or stop.
- Runs as **one Undo step**. Any error rolls the whole run back.
- Ends with a summary of what was created, skipped and placed.

![Run from Add-Ins > External Tools > Levels Creator](evidence/screenshots/levels-command.png)

## Result

One run on an empty project takes about 12 seconds and gives 100 Levels, 100 Floor Plans and 100 Sheets, with 100 views placed.

![Summary after the first run: 100 Levels, 100 Floor Plans and 100 Sheets created, 0 skipped, 100 views placed](evidence/screenshots/levels-summary.png)

## Names and numbers

Every name carries the height, so the Project Browser reads in order.

| Item | Pattern | Example (Level 50) |
|---|---|---|
| Level | `Level {n} – Elev {e} m` | `Level 50 – Elev 147 m` |
| Floor Plan | Same as the Level | `Level 50 – Elev 147 m` |
| Sheet number | `LVL-{n}` | `LVL-50` |
| Sheet name | `Sheet - ` + the Level name | `Sheet - Level 50 – Elev 147 m` |

First `Level 1 – Elev 0 m`, last `Level 100 – Elev 297 m`. Whole metres print without decimals.

![South elevation with Level 100 – Elev 297 m and Level 99 – Elev 294 m, next to the Floor Plans in the Project Browser](evidence/screenshots/levels-names.png)

![Sheet LVL-50 with the Level 50 floor plan centred on the title block](evidence/screenshots/levels-sheet.png)

![All 100 Levels in 3D, from 0 to 297 m](evidence/screenshots/levels-3d.png)

## Running it again

The second run in the video deletes Levels 49 to 51 and their Sheets first, then runs the command again.

![The duplicate dialog: 97 Levels and 97 Floor Plans already exist; Continue creating missing items or Stop without creating anything](evidence/screenshots/levels-duplicates.png)

| Choice | Result |
|---|---|
| **Continue creating missing items** (default) | Only the missing items are created: 3 Levels, 3 Floor Plans, 3 Sheets, 3 views placed. 97 of each are skipped |
| **Stop without creating anything**, or Cancel | One message: "Operation cancelled before any creation because duplicates were found." Nothing is created |

![After Continue: 3 created, 97 skipped, 3 views placed](evidence/screenshots/levels-continue.png)

![After Stop: Operation cancelled before any creation because duplicates were found](evidence/screenshots/levels-stop.png)

## Guards

| Case | What happens |
|---|---|
| No project is open | It stops with "No active Revit document is available." |
| The project has no Floor Plan type | It stops with a message. Nothing is created |
| Levels or Floor Plans with the same names exist | The dialog above, before any change |
| A sheet number already exists | That sheet is skipped and counted. Sheet numbers are never duplicated |
| No title block is loaded | Sheets are created without one, the plan is centred on the sheet, and the summary says so |
| Any error during the run | The message is shown and the whole run is rolled back |

## Installing

There is no installer. The add-in is installed by hand: an `.addin` manifest in Revit 2024's add-ins folder points to the DLL, and the command then appears under **Add-Ins > External Tools**.

## One Undo

All Levels, Floor Plans, Sheets and viewports are created inside one `TransactionGroup` that is merged with `Assimilate`, so Revit's Undo list shows a single entry.

![Revit's Undo list: Create levels, floor plans, and sheets for the second run, two Delete Selection entries, then Create levels, floor plans, and sheets for the first run](evidence/screenshots/levels-undo.png)

## How it is built

![How it works: check names, then Levels, Floor Plans, Sheets and viewports, all in one TransactionGroup so one Undo removes it all](evidence/screenshots/levels-creator-diagram.png)

- One `IExternalCommand`, started from **Add-Ins > External Tools**. All messages are TaskDialogs; there is no form and no input.
- **Duplicate check first:** existing Level names and non-template Floor Plan names are collected and compared exactly (case-sensitive) before the first transaction starts.
- **Floor Plans** use the first Floor Plan view type in the project. **Sheets** use the first title block type, which is activated first if needed.
- **Centring:** the viewport goes to the centre of the title block's bounding box on the sheet, or the centre of the sheet outline when there is no title block.
- **Units:** heights are set in metres and converted to Revit's internal units.

## How it is tested

No automated test project. Checked in real runs in Revit 2024 on 10 Dec 2026, recorded on video: the first run created 100 Levels, 100 Floor Plans and 100 Sheets with 100 views placed; a second run after deleting 3 Levels and their Sheets found 97 duplicates, then Continue created 3 of each and Stop created nothing; one Undo after Continue removed all it had created. Build: 0 warnings, 0 errors.

## Revit API used

`Level.Create`, `ViewPlan.Create`, `ViewSheet.Create`, `Viewport.Create` and `Viewport.CanAddViewToSheet`, `ViewFamilyType` with `ViewFamily.FloorPlan`, `FilteredElementCollector` with `OST_TitleBlocks`, `UnitUtils.ConvertToInternalUnits`, `TransactionGroup` with `Assimilate` and `RollBack`, and `TaskDialog` with command links.

## Limits

- The count (100) and the spacing (3 m) are fixed in the code.
- An existing Level or Floor Plan is reused by name. Its height or Level is not checked.
- If a Sheet number already exists, that Level's new plan is not placed on any sheet.
- Built and run in Revit 2024 only.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · BIM Developer · [Portfolio](https://ahmed20abozaid24-sudo.github.io/) · Project documentation only. Source code is not included.
