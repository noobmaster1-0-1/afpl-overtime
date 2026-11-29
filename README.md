# AFPL Overtime Form Generator

A browser-based tool for preparing overtime and off-day approval forms using the Excel template provided by each department.

The application is intended for use with department-specific employee lists and overtime forms. It fills the uploaded workbook and exports a completed Excel file.

## Using the application

1. Open the website in a modern browser.
2. Upload the employee list. The first worksheet must contain **ID** and **Name** columns. A section or work-station column can also be included.
3. Enter the department name.
4. Upload the department's overtime form in `.xlsx` format.
5. Review the detected worksheet and cell mappings. Correct any cell references that do not match the template.
6. Enter the work date, day type and purpose of the extra work.
7. Select employees, enter their IN and OUT times, and add any remarks.
8. Review the entries and generate the preview.
9. Download the completed Excel workbook and check it before submission.

A sample employee-list file can be downloaded from the application.

## Overtime calculation

The employee list assigns each employee a shift code:

- **G — General:** 08:00–17:00, including a 1-hour lunch break. For a normal working day, time outside 08:00–17:00 is overtime.
- **N — Noon:** 14:00–22:00, with no regular break. If work continues beyond 23:00, 1 hour is deducted for dinner.
- **E — Evening:** starts at 17:00. Enter the employee's scheduled end time in the `Shift End` column (for example, `01:00` or `02:00`). The app supports shifts that continue past midnight.

For government holidays and weekly off-days, elapsed time is reduced by 60 minutes. An OUT time earlier than IN is treated as ending on the following day.

## Employee and template files

- Employee list: `.xlsx`, `.xls` or `.csv`
- Overtime template: `.xlsx`
- Required employee-list columns: `ID`, `Name` and `Shift`
- Accepted shift values: `G`, `N` or `E`
- Optional employee-list column: `Section` or `Work Station`
- `Shift End` is required for E-shift employees and ignored for G and N.

The application includes a downloadable sample employee-list format with example rows for all three shifts. Replace the example employees with the actual employee data. Each department can provide its own overtime workbook. Review the detected cell mapping before generating a form. The available number of entries depends on the rows detected in the uploaded template.
## Employee and template files

- Employee list: `.xlsx`, `.xls` or `.csv`
- Overtime template: `.xlsx`
- Required employee-list columns: `ID` and `Name`
- Optional employee-list column: `Section` or `Work Station`

Each department can provide its own workbook. The application attempts to identify the relevant fields and data rows; the detected mapping should be checked before generating a form. The available number of employee entries depends on the rows detected in the uploaded template.

## Data handling

Employee lists and overtime templates are processed in the browser. The application does not upload these files to an application server or store them in a database. The Excel libraries are loaded from the jsDelivr CDN, so an internet connection is required when opening the application.

The original workbook's layout and formatting are retained where supported by the Excel library. Some advanced Excel features may not be preserved exactly. Always open and inspect the downloaded workbook before using it as an official record.

## Hosting

The site is a static web application and can be hosted with GitHub Pages. To publish it, open the repository's **Settings → Pages**, select **Deploy from a branch**, choose the `main` branch and the `/(root)` folder, then save.
