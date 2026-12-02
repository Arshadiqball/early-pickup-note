---
name: early-pickup-note
description: "Checks an early-pickup note against the time you were given. Use when telling a school you will pick a child up early."
license: MIT
---

# Early pickup

The clock time is the one you wrote down.

This is for Parents changing one pickup time. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "Early pickup for Cam Lopez at 13:40 on 2026-03-06.",
  "anchor": "early pickup",
  "fact": "Cam Lopez",
  "draft": "I will do early pickup for Cam Lopez at 13:40 on 2026-03-06."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
