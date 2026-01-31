# Packing List

## Background

- Dan has a Note in Notes.app called "Default Packing List".
- When Dan is going on a trip, he creates a new Note, copies in the contents of the default, and
  edits for the current trip.
- For most trips, one or two days before departure, Dan prints the trip-specific packing list on US
  8-1/2 x 11 paper.

## Goal

- Dan would like the printed version of the packing list to fit on one side of one page when
  possible, and on two sides of one page otherwise.
- Given that the items on the packing list are usually quite short, a two-column format is
  appropriate.
- However Notes.app does not allow for two-column printing.
- I think what I really need is a Shortcut that can be executed on macOS or iOS that takes a packing
  list note and prints it in two column format.

## Prototype

- I prototyped this process by copying the contents of a trip-specific list and pasting into a .md
  file.
- Then I had Claude create CSS for printing in two columns.
- I think I used Brett Terpstra's `apex` markdown processor also.
- Then printed the resulting html file.
