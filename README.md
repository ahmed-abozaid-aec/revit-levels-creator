# Levels Creator

**C# and Revit API · Level and view creation · Sheet/viewport placement**

## Overview

A Revit automation assignment that creates a predefined building-level documentation sequence: levels, floor plans, sheets and viewports.

Individual KAITECH Revit API assignment.

## What It Does

- Prepares 100 target levels at 3 m intervals, from 0 to 297 m.
- Uses predictable names for levels and plans and sequential sheet numbers.
- Checks existing target names and lets the user stop or continue with missing items.
- Attempts a sheet and centred viewport for each plan and reports creation, skip and warning counts.

## How It Works

1. Run the command in a suitable project.
2. Review any existing-target warning and choose whether to continue.
3. Inspect the created levels, floor plans, sheets and the operation summary.

## Technical Highlights

- C# and Revit API
- Level and view creation
- Sheet/viewport placement
- TransactionGroup
- Duplicate-name checks

## Scope and Limitations

- The level count and spacing are fixed rather than configurable UI inputs.
- An exact matching name is reused without validating every existing element's configuration.
- Sheet or viewport warnings can leave a created sheet without a placed view; intended counts are not guaranteed final counts.

**Model or data impact:** Creates project levels, plans, sheets and viewports; may activate a title block type.

## Validation and Evidence

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
