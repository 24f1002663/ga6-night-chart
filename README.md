# GA6 chart report

Daily revenue values read from an interactive two-week bar chart that has no CSV download.
A Playwright script selected each week, hovered every bar and captured the digit image shown in each tooltip.
The digits were decoded by exact bitmap matching, not estimated from the axis.
`report.json` holds the values; `extract.txt` holds the script and the steps to reproduce it.
