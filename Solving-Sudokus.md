## Terminology

**Number** - In Sudoku, we referer to a number meaning any number between 1 and 9.

**Cell** - Each square where we can have 1 and only 1 number inside.

**Group** - 9 cells arranged in a 3x3 pattern. There are 9 groups in a sudoku puzzle, also arranged in a 3x3 pattern.


## Logic Patterns

1. ### The Missing Number
> This is when in a group, column, or row there's only one missing number, then the missing number (from 1 to 9) is the one that fills the group, column, or row.

2. ### Group column/row direct deduction
> This is when you have a number present in 2 groups in a column (or a row) and the remaining group in that same column (or row) has the column where the 3rd number should go with 2 prefilled numbers already. Then the only empty cell should be where the missing 3rd number should go. Again, this could happen with a group-column combination or a group-row one.

3. ### Column row direct deduction
> Similar to pattern #2, this is when you have a column with 2+ empty cells and one of the missing numbers has occurrences present in all the rows but one. Then that row points where the missing number should go since all the other ones would conflict with the present numbers in those rows. This can be also evaluated in the opposite combination of row-column combination.

4. 
