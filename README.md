# Chargeback Dispute App

A small React tool that turns chargeback details into a ready-to-send dispute document.

## What it does

- Form for the dispute: merchant name, customer, transaction ID, date, amount, reason and customer communication
- Looks up the card-network reason code (for example Mastercard 4837, Visa 10.4) and suggests the evidence to include
- Live preview of the document, then one-click PDF download

## Stack

React (Create React App) · html2pdf.js

## Run locally

```bash
npm install
npm start
```

Reason codes and their suggested evidence live in `src/data/chargebackCodes.json`.
