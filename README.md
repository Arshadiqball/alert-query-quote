# alert-query-quote

People copying an alert query from the rule file.

The query line is copied from the rule file.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/alert-query-quote
```

Manual:

```bash
cp -r skills/alert-query-quote ~/.claude/skills/alert-query-quote
```

## Command

```bash
python skills/alert-query-quote/scripts/check.py check skills/alert-query-quote/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
