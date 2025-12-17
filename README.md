![DFD GROUP Banner](images/dfd-group-banner.jpg)

# 🚀Zoho Deluge Workflows – Version Control Repository

## 📚Repository Purpose

This repository provides a version-controlled environment for all custom Deluge scripts and workflow automations used across our Zoho modules (Invoice, Sales Order, Purchase Order, etc.). The aims are to:

- Track changes and maintain a history of all workflow scripts.
- Facilitate collaboration and code review.
- Enable easy rollback and deployment of previous versions.
- Standardize code structure and naming conventions.

---

## 🗂️Structure Overview

All business logic is organized under the `modules/` directory, separated by functional area:

- **invoice/** — Scripts related to invoice creation, processing, and integration.
- **purchaseorder/** — Scripts for managing purchase orders and their workflows.
- **purchasereceive/** — Scripts handling purchase receipts and related documents.
- **salesorder/** — Scripts for sales order calculations and transport document preparation.
- **vendors/** — Vendor-related scripts, such as credit balance monitoring.

Each `.deluge` file within the folders contains a single, logically separated workflow or utility function.  
File names follow a consistent naming convention for clarity and maintainability.

---

## 🏷️Naming Convention

To ensure consistency and clarity, all script files must follow these naming rules:

- **All lowercase** letters (except for well-known abbreviations).
- **Words separated by underscores** (`_`).
- **No spaces** or special characters.
- **Start with the module** or the main function (e.g., `invoice_`, `salesorder_`).
- **Be descriptive but concise**—include the main action and, if relevant, the context or language.
- For language-specific scripts, add `_bg` or `_en` at the end (e.g., `invoice_save_bg.deluge`).
- Utility or common functions can be prefixed with `utils_` or `common_`.

**Examples:**
- `invoice_send_email.deluge`
- `invoice_save_bg.deluge`
- `salesorder_prepare_docs.deluge`
- `purchasereceive_create_invoice.deluge`
- `vendors_credit_balance_exceeded.deluge`

---

## 📁Directory Structure
```text
images/
├── dfd-group-banner.png      # Your banner image
├── workflow-diagram.png      # (Optional) Automation diagram
modules/
├── invoice/
│   ├── invoice_utils_dropbox.deluge
│   ├── invoice_create_dfd_france.deluge
│   ├── invoice_save_bg.deluge
│   ├── invoice_save_en.deluge
│   └── invoice_send_email.deluge
├── purchaseorder/
│   └── purchaseorder_to_salesorder.deluge
├── purchasereceive/
│   ├── purchasereceive_utils_invoice_bill.deluge
│   ├── purchasereceive_create_bill.deluge
│   ├── purchasereceive_create_invoice.deluge
│   ├── purchasereceive_send_invoice_email.deluge
│   └── purchasereceive_upload_sticker_dropbox.deluge
├── salesorder/
│   ├── salesorder_calculation.deluge
│   ├── salesorder_prepare_docs_dfd_france.deluge
│   └── salesorder_prepare_docs.deluge
└── vendors/
    └── vendor_credit_balance_exceeded.deluge
README.md
```
