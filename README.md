# Aegis 1.0

A phone-first inspection tool from WebWalker LLC. One page, no installs, no outside code.

## What it does

1. Opens .rar, .zip, .xlsx, and loose picture files
2. Shows every picture, numbered, and counts pictures in against pictures opened
3. Scans barcodes (EAN-13 and UPC-A) and checks them against the UPCs in the Excel files
4. Lists what would not scan, so a person can check it by phone
5. Writes a BLUE working report to copy, and saves the pictures as a plain .zip

A barcode counts as verified only when the scanner reads it and a person approves the picture.

## What it does not do

- It does not read printed words, prices, colors, or spelling, and it does not judge finish.
- It does not open password-protected or split .rar files, .7z files, or old .xls files.
- If one picture shows two labels with the same UPC, it cannot tell you that both were read.

## Privacy

Files are opened inside the browser and are never uploaded. The page blocks all network connections.
Review marks and notes are saved in that browser only.

**Never put inspection pictures, spreadsheets, reports, or customer names in this repository.**

## Files

- `index.html`: the whole tool
