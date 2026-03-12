# Document-Automation-Template-using-N8N
This is template for document automation which uses ocr and google gemini to extract data from pdf and process it and sends it to client

# Email Invoice Processor (OCR + AI): n8n Workflow

This n8n workflow automatically reads invoice attachments from email, extracts text using OCR, converts the text into structured invoice data using AI, and sends the processed result back via email.

## Overview

The workflow performs the following steps:

1. Monitors an email inbox for new messages.
2. Detects and extracts invoice attachments.
3. Sends the attachment to an OCR API to extract text.
4. Sends the extracted text to Google Gemini AI.
5. Converts the text into structured invoice data.
6. Emails the processed invoice information back to the sender.

## Features

- Automatic email monitoring
- OCR-based invoice text extraction
- AI-powered invoice data structuring
- Automatic email response
- Fully automated workflow

## Requirements

- n8n installed
- IMAP email account
- SMTP email account
- OCR API key (OCR.space)
- Google Gemini API key
