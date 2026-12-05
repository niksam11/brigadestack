- `brigade outcome diff` now exits 2 and names the file when a fork projection is
  missing or is not a JSON object, instead of treating it as empty and printing
  `changed: none`. A projection with an empty `artifacts` map still compares as before.
