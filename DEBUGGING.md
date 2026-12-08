# Debugging notes

## What the code does

<!-- Replace this comment with your explanation of the split_bill data flow. -->
split_bill` divides a restaurant bill, including a tip, among a number of people and returns each person's share in dollars and cents.

The data flow, step by step:

1. **Validate inputs.** `people` must be a positive integer (not a boolean). The subtotal and the tip rate cannot be negative.
2. **Convert to Decimal.** The subtotal and tip rate are converted to `Decimal` through strings, which avoids floating-point error.
3. **Calculate the total.** The tip is added to the subtotal, and the total is rounded to cents using round-half-up.
4. **Divide and round.** The rounded total is divided by the number of people, and that single share is rounded to cents.
5. **Return the result.** The same rounded share is returned for every person.

The key point is that rounding happens on the per-person share, and then that share is repeated. The function never checks that the shares add up to the total from step 3.

## Baseline evidence

<!-- Replace this comment with the command you ran and what its result established. -->
Command I ran: python -m pytest -q

Result: 7 passed in 0.02s

What the visible tests establish: a zero subtotal returns zero-valued shares, invalid person counts are rejected, and negative subtotals or tip rates are rejected. I confirmed this by reading `tests/test_bill_splitter.py`: YES`.

What they do not establish: correct splitting for a positive total, tip handling, or what happens to leftover cents. So a passing run does not show that the amounts add up.


## Hypothesis

<!-- Replace this comment with a specific, falsifiable explanation for the reported cent mismatch. -->
When the rounded total cannot be divided evenly into whole cents, the returned shares will not add up to that total, because each share is rounded separately and then repeated.

Predictions a test could check, using no tip:

- Splitting 0.05 between 2 people gives 0.025 per person, which rounds to 0.03. The shares sum to 0.06, so a cent appears.
- Splitting 0.04 among 3 people gives 0.01333..., which rounds to 0.01. The shares sum to 0.03, so a cent disappears.

This hypothesis is wrong if either sum equals the original total. I have not run these examples yet. `[FILL IN: result after running them]`
