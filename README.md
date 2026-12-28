# AI Invoice Processing System

An AI-powered invoice processing workflow built using **n8n, Google Gemini, and Google Sheets** to automatically extract, validate, and store invoice information from PDF files.

## Project Overview

This project automates the initial invoice-processing process. Users upload an invoice PDF through a webhook, and AI extracts the relevant information.

The workflow validates the invoice number and follows the appropriate path depending on whether the required information is available.

## Technologies Used

- **n8n** – Workflow automation
- **Google Gemini** – AI-powered invoice data extraction
- **Google Sheets** – Invoice record storage
- **Gmail** – Email notifications
- **Webhook** – PDF invoice upload
- **PDF Extraction** – Text extraction from uploaded invoices

## Workflow Process

### Successful Invoice Processing
![Successful Workflow](workflow-success.png)

### Invoice Validation Failure
![Failure Workflow](workflow-failure.png)

1. Receive an invoice PDF through a webhook.
2. Extract text from the PDF.
3. Send the extracted text to Google Gemini.
4. Extract invoice details in JSON format.
5. Parse the AI-generated JSON response.
6. Validate whether the invoice number is present.
7. If valid:
   - Save invoice details to Google Sheets.
   - Send a success email.
8. If the invoice number is missing:
   - Send a failure notification email.

## Invoice Information Extracted

- Vendor Name
- Invoice Number
- Invoice Date
- Due Date
- Subtotal
- GST Amount
- Total Amount
- Currency

## Error Handling

The workflow includes conditional validation using an IF node.

- **Valid invoice:** Records are saved and a confirmation email is sent.
- **Missing invoice number:** A failure notification is sent.

## Testing

Tested using two PDF scenarios:

- A PDF containing an invoice number.
- A PDF without an invoice number.

Both success and failure paths were tested successfully.

## Limitations

- Designed for text-readable PDF invoices.
- Scanned/image-based PDFs may require OCR integration.
- Does not currently detect duplicate invoices.
- The webhook has no authentication configured in this demonstration.
- Invoice validation currently checks whether the invoice number is present; it does not verify financial or tax accuracy.

## Setup Instructions

1. Import the workflow JSON file into n8n.
2. Configure Google Gemini credentials.
3. Configure Google Sheets credentials and select your spreadsheet.
4. Configure Gmail credentials and recipient email.
5. Replace the placeholder spreadsheet ID and email address.
6. Activate the workflow.
7. Send a PDF invoice to the webhook endpoint.

**Note:** The exported workflow contains placeholder configuration values. You must connect your own credentials and configure your spreadsheet and email before running it.

---

**Built as a practical AI automation portfolio project using n8n.**
