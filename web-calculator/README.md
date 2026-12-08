# Web Calculator

> A single-file browser calculator that keeps a history of your calculations.

**keypad / keyboard → evaluator → result + history entry → localStorage**

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole app: markup, styles and script. No build step, no dependencies besides Google Fonts. |

## Prerequisites

- Any modern browser (Chrome, Edge, Firefox, Safari).

## Usage

Open `index.html` in a browser (double-click it, or serve the folder):

```bash
python3 -m http.server 8000 --directory web-calculator
```

Then browse to `http://localhost:8000`.

- Operators: `+ − × ÷`, `%` (divides the value before it by 100), parentheses, decimals, leading minus.
- The result previews live as you type; **=** (or Enter) saves the calculation to **History**.
- After `=`, an operator continues from the result; a digit starts a new calculation.
- Click a history entry to load its result; `×` deletes one entry; **Clear history** removes all.
- Keyboard: digits, `+ - * /`, `%`, `( )`, `Enter`/`=`, `Backspace`, `Esc` (clear).

## Verification

| Test | How | Expected |
|------|-----|----------|
| Precedence | `2+3*4` Enter | `14` |
| Parentheses | `(2+3)*4` Enter | `20` |
| Float rounding | `0.1+0.2` Enter | `0.3` |
| Percent | `50%` Enter | `0.5` |
| Divide by zero | `7/0` Enter | `Can't divide by 0`, nothing added to history |
| Unbalanced | `2*(3` Enter | `Missing )` |
| History persists | Calculate, reload the page | Entries still listed, newest first |

## Notes

- Expressions are parsed with a small recursive-descent evaluator, not `eval()`.
- Results are rounded to 12 significant digits to hide floating-point noise.
- History lives in the browser's `localStorage` (key `calc-history-v1`), capped at 200 entries. It is per browser/device and is not synced.
