# ISIC Metadata CSV Validator

A client-side CSV validator for ISIC metadata using Pyodide to run Python directly in the browser.

## Features

- Validates CSV files against the `MetadataRow` schema from the `isic-metadata` library
- Runs entirely in the browser - no server required
- Error batching for cleaner output
- Sample adversarial CSV for testing edge cases

## Usage

1. Open the app in your browser
2. Upload a CSV file or click "Try Sample CSV" to test with pre-loaded data
3. View validation results with detailed error messages

## Local Development

Just open `index.html` in any modern web browser. No build process or server required.
