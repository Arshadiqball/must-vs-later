# must-vs-later

People splitting this release from later.

Keep and cut are copied from the source and do not overlap.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/must-vs-later
```

Manual:

```bash
cp -r skills/must-vs-later ~/.claude/skills/must-vs-later
```

## Command

```bash
python skills/must-vs-later/scripts/check.py check skills/must-vs-later/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
