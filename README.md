# ga6-chart-output
Output Repository (ga6-chart-output): Receives a single sanitized commit containing report.json, README.md, and extract.txt, then submits the exact commit permalink to GA6 until Best score: 1 is recorded.

Daily Revenue Chart Extraction

Assignment Details

- Assignment ID: "ae8faf0d0f7070ea52f8d50d"
- Source: Interactive Daily Revenue Chart
- Currency: USD
- Data points: 12 (D01–D12)

Repository Contents

File| Description
"report.json"| Extracted assignment ID and exact daily revenue values.
"extract.txt"| Extraction methodology and recorded revenue values.
"README.md"| Project documentation.

Extraction Method

The revenue values were obtained from the interactive chart using its date-selection controls.

For each date code (D01–D12):

1. Select the corresponding date.
2. Read the exact revenue displayed beneath the chart.
3. Record the value as a whole-dollar integer.
4. Map the value to its corresponding date code.

Data Format

The "report.json" file contains:

- "assignment": The assignment identifier.
- "values": Date codes mapped to their exact revenue values.

Validation

- All 12 date codes are included.
- Revenue values are represented as integers.
- No chart-axis estimates are used.

Output

The final extracted data is available in "report.json".
