# Billing Reconciler

Excel comparison tool to detect unbilled and extra billed records in medical billing.

## Features
- Compare two Excel files (To-Be-Billed vs Already-Billed)
- Detects unbilled records (missing from portal)
- Detects extra billed records (not in source)
- Supports jumbled columns
- DOS dates in MM/DD/YYYY format
- Export results to Excel

## How to Use
1. Upload your "To Be Billed" Excel file
2. Upload your "Already Billed" Excel file
3. Click "Compare & Detect"
4. Download results as Excel file

## Technologies Used
- HTML5, CSS3, JavaScript
- SheetJS (XLSX) for Excel parsing
- FileSaver.js for downloads
