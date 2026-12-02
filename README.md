# sale-price-facts

People writing the price they already agreed.

The price is the agreed number. The draft does not use the word warranty.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/sale-price-facts
```

Manual:

```bash
cp -r skills/sale-price-facts ~/.claude/skills/sale-price-facts
```

## Command

```bash
python skills/sale-price-facts/scripts/check.py check skills/sale-price-facts/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
