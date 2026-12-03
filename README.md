# go-live-checklist

People about to ship.

Every required check is marked done.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/go-live-checklist
```

Manual:

```bash
cp -r skills/go-live-checklist ~/.claude/skills/go-live-checklist
```

## Command

```bash
python skills/go-live-checklist/scripts/check.py check skills/go-live-checklist/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
