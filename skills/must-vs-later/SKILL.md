---
name: must-vs-later
description: "Keep and cut are copied from the source and do not overlap. Use when splitting this list."
license: MIT
---

# Must versus later

Keep and cut are copied from the source and do not overlap.

This is for People splitting this release from later. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the source. Copy lines into keep or cut, not both.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "source": "Reject a mismatched total. Redesign the settings page.",
  "keep": [
    "Reject a mismatched total"
  ],
  "cut": [
    "Redesign the settings page"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show keep, then cut.

Ask: Ship it, or change it?
