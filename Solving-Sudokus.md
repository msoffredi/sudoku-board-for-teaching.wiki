## Terminology

**Number** - In Sudoku, we referer to a number meaning any number between 1 and 9.

**Cell** - Each square where we can have 1 and only 1 number inside.

**Group** - 9 cells arranged in a 3x3 pattern. There are 9 groups in a sudoku puzzle, also arranged in a 3x3 pattern.

## Difficulty Levels

**T** - Trivial

**E** - Easy

**M** - Moderate

**D** - Difficult

*A **+ sign** after a letter means "a bit more difficult than...", e.g., E+ means "a bit more difficult than easy but not quite moderate"*

## Logic Patterns

1. ### The Missing Number (T)
> This is when in a group, column, or row there's only one missing number, then the missing number (from 1 to 9) is the one that fills the group, column, or row.

2. ### Column **or** row reducing a group (E)
> This is when you have a number, and by looking at all the columns **or** rows already covered for a given number missing in a given group, there's only one available cell where the number could go.

3. ### Column **and** row reducing a group (E+)
> Similar to pattern #2, this one is a bit more complicated because it combines all 3 dimensions: columns, rows, and groups. This is when you have a number, and by looking at all the columns **and** rows already covered for a given number missing in a given group, there's only one available cell where the number could go.

4. ### Column row direct deduction (M)
> Similar to pattern #2, this is when you have a column with 2+ empty cells and one of the missing numbers has occurrences present in all the rows but one. Then that row points where the missing number should go since all the other ones would conflict with the present numbers in those rows. This can be also evaluated in the opposite combination of row-column combination.

5. ### Virtual column/row (D-D+)
> This is a level up to any of the previous patterns #2-4 where we eliminate a column or row without knowing exactly where a number goes but knowing it goes in that column/row. This happens frequently when you don't have any other column or row as an option, but still, you have 2 or more cell candidates where the number may end up entered. If this pattern is used combined with an easy one (E or E+), then its difficulty is D as difficult, but if it is combined with a moderate (M or M+) pattern, then its difficulty is D+.

6. ### Double Virtual column/row (VD-VD+)
> This is a situation where 2 previously detected virtual columns can be combined into 2 more cross-detected virtual columns/rows since the numbers inevitably go in one or the other cells on each previously detected virtual column, creating 2 new virtual rows/columns to be used to eliminate other areas. Similar to #5, this pattern is typically combined with another pattern #2-4. In some cases, it could be combined with #5 too.