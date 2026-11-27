# Python OOP Activities

Practice exercises from Unit 2 of the FNB App Academy (OOP, File Handling & Error Management).

## Cat class (`Zoo.py`)

A `Cat` class with a name and a colour. Each cat can meow and jump.
I added the colour to the constructor, wrote a `jump()` method that prints how high
the cat jumps, made a third cat, and changed one cat's colour after it was created.

## Long-term storage (`longterm.py`)

Multiplies a starting number by a list of values, divides by a second number,
and saves the result to `calculations.txt`. It then reads the file back and prints it.

- It checks for division by 0 before dividing and shows a message instead of crashing
- It opens the file in append mode (`'a'`) so earlier results aren't erased
- Reading and writing are wrapped in `try/except`, so a missing file doesn't crash the program

## How to run

python Zoo.py
python longterm.py

Press Enter when it waits for input to run the demo.
