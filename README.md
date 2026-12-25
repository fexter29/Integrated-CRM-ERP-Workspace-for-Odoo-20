# Unified CRM and ERP Workspace for Odoo 20

A sales and procurement team can follow one inquiry from the first buyer request through supplier quotes, sales orders, purchasing, delivery and invoicing. The workspace keeps the inquiry in view while the team works with native Odoo documents.

**Repository scope** — This repository contains a project overview and workflow diagram. It does not include installable add-ons, deployment files or business records.

## How an inquiry moves through the team

```mermaid
flowchart TD
    A[Capture a lead] --> B{Worth pursuing?}
    B -->|Research needed| C[Record sourcing gaps and schedule a review]
    C --> B
    B -->|Yes| D[Convert to an opportunity]
    D --> E[Add products, quantities and photos]
    E --> F[Request prices privately from vendors]
    F --> G[Compare offers per item]
    G --> H[Set buyer prices and review margin]
    H --> I[Preview and share the Odoo quotation]
    I -->|Revision requested| F
    I -->|Buyer accepts| J[Confirm the sales order]
    J --> K[Confirm the selected purchase orders]
    K --> L[Record receipts and delivery]
    L --> M[Review customer invoices and vendor bills]
```

## What the workspace covers

| Area | What the team can do |
| --- | --- |
| Dashboard | Review the sales pipeline, overdue follow-ups, urgent inquiries and high-value opportunities. Switch between personal and team views according to access rights. |
| Lead management | Capture inquiries, assign owners, set urgency and ticket size separately, and convert qualified leads while retaining their history. |
| Product selection | Add multiple items, find or create products, and choose which photos appear in the buyer quotation. |
| Vendor sourcing | Select several vendors at once, send separate requests for quotation (RFQs), record partial replies and compare unit cost, availability, condition, delivery time and validity. |
| Pricing | Select an offer for each item, enter a selling price or apply a markup, and review estimated gross profit and margin before quoting. |
| Communication | Review editable messages, choose WhatsApp or email, preview PDFs and manage follow-ups. Reminder text excludes prices. |
| Orders and invoices | Open linked Odoo sales orders, purchase orders, stock transfers, customer invoices and vendor bills from the CRM dashboard. |
| Team coordination | Assign tasks, track deadlines, review activity history and share internal knowledge with authorized users. |

## Design principles

- Keep each vendor's request private and keep supplier costs out of buyer-facing quotations.
- Preserve earlier negotiation rounds so the team can trace how an offer changed.
- Show the recipient and document before sending. Keep drafting, sharing and order confirmation separate.
- Use native Odoo records for commercial documents, inventory movements and accounting.

## Technology

The workspace extends **Odoo 20 Enterprise** using Python, the Odoo ORM and PostgreSQL. The interface uses JavaScript, Owl, XML and CSS. QWeb renders PDF reports. Messaging uses email and an OpenWA integration for WhatsApp.
