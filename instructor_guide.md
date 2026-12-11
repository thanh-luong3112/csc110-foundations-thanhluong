# Instructor Guide: Predict the Output

**Topic:** Functions (print vs. return)

## Learning goals

By the end of this activity, students will be able to:
1. Explain the difference between `print` and `return`: `print` only shows a value on the screen, while `return` sends the value back to the code that called the function.
2. Predict what a function call gives back, and fix code that does not save a function's returned value.

## Mistakes this activity targets

1. **Thinking `print` and `return` do the same thing.** Students print a value inside a function and expect to be able to store or use it afterward.
2. **Forgetting to save a returned value.** Students call a function like `add_shipping(price)` and expect `price` to change, without writing `price = add_shipping(price)`.

## Materials

- Printed copies of `worksheet.md`, one per student
- A computer and projector with Thonny open

---

## Step-by-step

### Step 1: Introduce the activity 

**Instructor:** Hand out the worksheet. Explain the routine, which contains predicting on your own first, then talking with your partner, then running the code together. Remind students not to run the code before predicting. Being wrong is fine and is useful.

**Students:** Write their names and their partner's name on the worksheet.

### Step 2: Prompt 1, print vs. return 

**Students:** Spend 1 minute predicting on their own, then 2 minutes comparing with their partner.

**Instructor:** Ask for a show of hands:
- "Who thinks it prints `10` twice?"
- "Who thinks it prints `10` and then `None`?"

Run the code on the projector. Ask one pair who predicted correctly to explain why the second line is `None`.

### Step 3: Prompt 2, saving the returned value 

**Students:** predict then compare with their partner.

**Instructor:** Ask for a show of hands:
- "Who thinks it prints `20`?"
- "Who thinks it prints `25`?"

Run the code. Ask a pair to explain why `price` is still 20.

### Step 4: Prompt 3, fix the issue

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

### Step 5: Exit ticket and wrap-up 

**Students:** Answer the exit ticket at the bottom of the worksheet on their own and hand it in.

**Exit ticket answer:** The code prints `6`. `triple(4)` returns 12, but that value is never saved so it does not return. Only `triple(2)` is saved in `num`. 

**Instructor:** Ask the class: "When should a function use `return` instead of `print`?" Sum up: use `return` when other code needs to save or use the value, and use `print` when you want to show it on the screen.
---

## What to look for

- If a student predicts `10` twice in Prompt 1, they still think `print` gives back a value like `return` does (Mistake 1).
- If a student predicts `10` and `None` and can explain that there is no `return`, they understand the difference.
- If a student predicts `10` and `None` but can't explain why, they may have guessed. Ask them what is stored in `result`.
- If a student predicts `25` in Prompt 2, they think calling a function changes the variable even when the result isn't saved (Mistake 2).
- If a student predicts `20` and says the result was never saved, they understand correctly.
- In Prompt 3, if a student prints the right number but still doesn't use `return` or save the value, they haven't fully fixed the mistake.
- On the exit ticket, an answer of `12`, or `12` and `6`, shows Mistake 2 is still there. 
