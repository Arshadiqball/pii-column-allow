# pii-column-allow

People choosing which columns a report may use.

Every column is on the approved list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pii-column-allow
```

Manual:

```bash
cp -r skills/pii-column-allow ~/.claude/skills/pii-column-allow
```

## Command

```bash
python skills/pii-column-allow/scripts/check.py check skills/pii-column-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
