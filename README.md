# stop-word

People setting stop sequences the template already lists.

Every stop sequence is on the template.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/stop-word
```

Manual:

```bash
cp -r skills/stop-word ~/.claude/skills/stop-word
```

## Command

```bash
python skills/stop-word/scripts/check.py check skills/stop-word/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
