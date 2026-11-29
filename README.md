# Overtime Form Generator

A public, browser-based overtime Excel form generator designed for department-specific templates.

## Deploy with GitHub Pages
1. Create a **public** repository named `overtime-form-generator`.
2. Upload `index.html` and this `README.md` to the repository root.
3. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. GitHub Pages will publish the site at `https://YOUR-USERNAME.github.io/overtime-form-generator/`.

## Features
- Employee list upload (`.xlsx`, `.xls`, `.csv`) with `ID` and `Name` columns.
- Department is free text.
- Upload a separate Excel template for each department.
- Header/cell detection with editable cell mapping.
- Browser-side workbook editing and download.
- No login, database, backend, or server-side file storage.

## Notes
- ExcelJS and SheetJS are loaded from jsDelivr CDN.
- Workbook preservation is best-effort: advanced Excel features not supported by ExcelJS may not round-trip perfectly. Always inspect the generated workbook before operational use.
- Files are processed locally in the browser.
