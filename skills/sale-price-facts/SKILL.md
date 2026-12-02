---
name: sale-price-facts
description: "Checks a private-sale note against the agreed price. Use when writing a bill of sale for a used item or a private car sale."
license: MIT
---

# Private sale facts

The price is the agreed number. The draft does not use the word warranty.

This is for People writing the price they already agreed. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "Used bike. Sale price 350. Buyer Sam. Date 2026-03-11.",
  "anchor": "sale price",
  "fact": "used bike",
  "draft": "The used bike sale price is 350 to Sam on 2026-03-11."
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
