# early-pickup-note

Parents changing one pickup time.

The clock time is the one you wrote down.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/early-pickup-note
```

Manual:

```bash
cp -r skills/early-pickup-note ~/.claude/skills/early-pickup-note
```

## Command

```bash
python skills/early-pickup-note/scripts/check.py check skills/early-pickup-note/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
