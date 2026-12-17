# GA6 chart report

Daily revenue values read from an interactive chart that has no CSV download.
A Playwright script hovered every date on the chart and captured the digit image shown in each tooltip.
The digits were decoded by exact bitmap matching, not estimated from the axis.
`report.json` holds the values; `extract.txt` holds the script and the steps to reproduce it.
