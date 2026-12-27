# Password Strength Checker

Rates a password as Weak, Moderate, Strong or Exceptional and says how to improve it.
Needs Python 3.8+ and no extra packages. On Windows, type `py` instead of `python`.

## Run

    python checker.py           # type a password (input is hidden)
    python checker.py --demo    # rate made-up examples
    python -m unittest -v       # run the tests
    python checker.py --wordlist mylist.txt

## Policy

At least 12 characters, with an uppercase letter, a lowercase letter, a digit and a special character.

## How strength is scored

1. **Entropy estimate**: `length x log2(pool size)`. The pool is the sum of the character
   types used: 26 lowercase, 26 uppercase, 10 digits, 33 symbols, 100 for non-ASCII.
   Characters that only continue a repeat or sequence (`aaa`, `123`, `qwe`) are not counted.
2. **Rating by entropy**:

   | Bits | Rating |
   |---|---|
   | under 40 | Weak |
   | 40 to under 60 | Moderate |
   | 60 to under 80 | Strong |
   | 80 or more | Exceptional |

3. **Caps**: failing any policy rule limits the rating to Moderate.
   A match in the leaked list, including disguises like `P@ssw0rd123!`, is always Weak.

## Limitations

- The entropy figure assumes random characters, so it overrates passwords built from words or names.
- `leaked.txt` is a tiny sample list for demonstration, not a real breach database.
- Do not test real passwords for screenshots or demos.
