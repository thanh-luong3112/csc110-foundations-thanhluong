# Instructor Guide: Predict the Output

**Topic:** Functions (print vs. return)
**Time:** about 25 minutes
**Format:** pairs

## Learning goals

By the end of this activity, students will be able to:
1. Explain the difference between `print` and `return`: `print` only shows a value on the screen, while `return` sends the value back to the code that called the function.
2. Predict what a function call gives back, and fix code that does not save a function's returned value.

## Mistakes this activity targets

1. **Thinking `print` and `return` do the same thing.** Students print a value inside a function and expect to be able to store or use it afterward.
2. **Forgetting to save a returned value.** Students call a function like `add_shipping(price)` and expect `price` to change, without writing `price = add_shipping(price)`.

## Materials

- Printed copies of `worksheet.md`, one per student
- A computer and projector with Thonny (or any Python editor) open, to run each snippet for the class
- Optional: sticky notes, if you want students to post answers instead of raising hands

## Before class

- Print the worksheets.
- Type or paste the two snippets into Thonny so you can run them quickly.
- Plan pairs ahead of time, or have students pair with a neighbor.

---

## Step-by-step

### Step 1: Introduce the activity (3 min)

**Instructor:** Hand out the worksheet. Explain the routine: predict on your own first, then talk with your partner, then we run the code together. Remind students not to run the code before predicting. Being wrong is fine and is useful.

**Students:** Write their names and their partner's name on the worksheet.

### Step 2: Prompt 1, print vs. return (6 min)

**Students:** Spend 1 minute predicting on their own, then 2 minutes comparing with their partner.

**Instructor:** Ask for a show of hands:
- "Who thinks it prints `10` twice?"
- "Who thinks it prints `10` and then `None`?"
- "Anything else?"

Run the code on the projector. Ask one pair who predicted correctly to explain why the second line is `None`.

**Key point to say:** `double` prints the answer but has no `return`, so it sends nothing back. In Python, "nothing" is `None`, so `result` is `None`.

### Step 3: Prompt 2, saving the returned value (6 min)

**Students:** Same routine: predict alone, then compare with their partner.

**Instructor:** Ask for a show of hands:
- "Who thinks it prints `20`?"
- "Who thinks it prints `25`?"

Run the code. Ask a pair to explain why `price` is still 20.

**Key point to say:** `add_shipping` does return 25, but the code never saves it. The value is thrown away. Calling a function does not change `price` unless you assign the result back to it.

### Step 4: Prompt 3, fix it (6 min)

**Students:** Work in pairs to rewrite both snippets on the worksheet.

**Instructor:** Walk around and check fixes. When most pairs are done, ask one pair to share each fix and run it on the projector.

Expected fixes:
```python
def double(x):
    return x * 2

result = double(5)
print(result)        # prints 10
```
```python
def add_shipping(price):
    return price + 5

price = 20
price = add_shipping(price)
print(price)         # prints 25
```

### Step 5: Exit ticket and wrap-up (4 min)

**Students:** Answer the exit ticket at the bottom of the worksheet on their own and hand it in.

**Exit ticket answer:** The code prints `6`. `triple(4)` returns 12, but that value is never saved, so it is lost. Only `triple(2)` is saved in `num`. A student who answers `12` or `12` and `6` is showing Mistake 2.

**Instructor:** Ask the class: "When should a function use `return` instead of `print`?" Sum up: use `return` when other code needs to save or use the value, and use `print` when you only want to show it on the screen.

---

## What to look for

| What you see or hear | What it shows |
|---|---|
| Predicts `10` twice in Prompt 1 | Still thinks `print` gives a value back the same way `return` does (Mistake 1). |
| Predicts `10`, `None` and explains "there's no return, so `result` is empty" | Understands the difference between `print` and `return`. |
| Predicts `10`, `None` but can't explain why | May have guessed. Ask a follow-up: "What is stored in `result`?" |
| Predicts `25` in Prompt 2 | Thinks calling a function changes the variable automatically (Mistake 2). |
| Predicts `20` and says "the result isn't saved" | Understands that a returned value has to be stored. |
| In Prompt 3, adds `return` but keeps `print` inside the function | Partly fixed. The code works, but they may still think the function needs both. |
| In Prompt 3, writes `add_shipping(price)` and `print(add_shipping(price))` but never updates `price` | Can use the returned value, but hasn't connected it to saving the value in a variable. |
| Exit ticket says `print` and `return` "both give you the answer" | Mistake 1 is still there. Follow up with this student. |

If many students show the same mistake in the show of hands, slow down and run one more example on the projector before moving to the next step.
