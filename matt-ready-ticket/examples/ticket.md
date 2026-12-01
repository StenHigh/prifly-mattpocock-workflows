# Issue 17 — Keep the header in an empty export

The CSV export of an empty report must contain exactly one line, `date,total`.
A report with rows must keep its existing header and rows. Verify the behaviour through the public export function.
