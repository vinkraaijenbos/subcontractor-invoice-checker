# subcontractor-invoice-checker
Automated invoice verification workflow for construction companies — built with n8n and the Anthropic API
Subcontractor Invoice Checker
An automated workflow that checks subcontractor invoices against agreed contract rates and instantly flags discrepancies, built with n8n and the Anthropic API.
## The Problem
Construction and logistics companies often work with dozens of subcontractors simultaneously. Invoices come in by email, and someone has to manually check every single one against the agreed rate. It is time-consuming, error-prone, and nobody enjoys doing it.
This workflow automates that entire process.
## How It Works

Gmail monitors incoming emails any unread email with "Invoice" in the subject triggers the workflow
Claude (Anthropic API) extracts invoice data company name, invoice number, project, days worked, rate, and total amount are pulled from the email automatically
Google Sheets lookup the extracted company name is matched against a contract rates sheet containing agreed rates per subcontractor
Claude verifies the invoice the invoiced rate is compared to the agreed rate and returns a verdict:

   - ✅ APPROVED: rates match exactly
   - ⚠️ FLAGGED: invoiced rate is higher by less than 20%
   - ❌ REJECTED: invoiced rate is higher by 20% or more


Audit log updated every processed invoice is logged automatically in a Google Sheet with date, company, verdict and recommended action
Email notification sent a formatted HTML email is delivered instantly with the full breakdown, discrepancy amount, and recommended next step

## Tech Stack

n8n workflow automation
Anthropic API (Claude Haiku) invoice data extraction and verification
Google Sheets API contract rates database and audit logging
Gmail API email trigger and notification delivery

## Setup
To use this workflow yourself you will need:

A running n8n instance (cloud or self-hosted)
An Anthropic API key
A Google account with OAuth credentials for Sheets and Gmail
A Google Sheet with your subcontractor contract rates (columns: Company Name, Agreed Rate, Work Type, Project Name, Contract Start, Contract End)
A second Google Sheet for the audit log

Import the workflow JSON into n8n, connect your credentials, and the workflow runs automatically from that point on.
## Results

Processes invoices in seconds instead of minutes
Catches overcharges automatically before payment
Creates a full audit trail of every invoice processed
Zero manual work required after setup




Built by Vincent Kraaijenbos, automation workflows for logistics and construction companies in Rotterdam.
🔗 LinkedIn
