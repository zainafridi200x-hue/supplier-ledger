# Supplier Ledger

A lightweight browser-based supplier and business ledger.

## Features
- Supplier contact records and balances
- Purchase records and supplier payment tracking
- Sales records with automatic gross profit calculation
- Expense tracking and automatic net profit calculation
- Dashboard totals and recent activity
- Export all records as a JSON backup

## Run
Open `index.html` in a modern browser. No build step or server is required.

## Profit calculation
- Gross profit = recorded sales revenue − cost of goods entered on each sale
- Net profit = gross profit − recorded operating expenses
- Supplier balance = recorded purchases − supplier payments

**Important:** Enter the cost of goods on each sale for accurate profit reporting. Purchase records track supplier liabilities separately and are not automatically treated as cost of goods sold, to avoid double counting. Data is stored in the browser on the device where it is entered. Use Export backup regularly; clearing browser data can remove records.
