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

- **Normal working day:** Time outside the standard 08:00–17:00 working period is counted as overtime.
- **Government holiday or weekly off-day:** The elapsed time is reduced by a 60-minute break. The result cannot be negative.
- **Overnight work:** An OUT time earlier than the IN time is treated as ending on the following day.
- **14:00–22:00 shift:** For employee IDs 33144 and 33040, the application may ask whether the entry belongs to this shift when the entered times are close to the shift hours.

The calculation is shown in hours. Please verify the result against the applicable attendance and overtime rules before submitting the form.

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
