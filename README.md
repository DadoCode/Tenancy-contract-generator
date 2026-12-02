<h1 align="center">Contract Studio</h1>

<p align="center"><b>Tenancy agreements, management agreements and invoices from one page.<br>Checked before they exist. Branded. Logged.</b></p>

<p align="center"><img src="images/demo.gif" alt="Demo: filling in a tenancy, a deposit over the legal limit being blocked, the PDF being made, an invoice building up live, and the records list" width="880"></p>

<p align="center">
  <img alt="Three document types" src="https://img.shields.io/badge/documents-3-182538?style=flat-square">
  <img alt="Output" src="https://img.shields.io/badge/output-PDF-182538?style=flat-square">
  <img alt="Automated tests" src="https://img.shields.io/badge/automated%20tests-70-1d6b45?style=flat-square">
  <img alt="Runs on" src="https://img.shields.io/badge/runs%20on-Cloudflare-f38020?style=flat-square">
  <img alt="Status" src="https://img.shields.io/badge/status-in%20use-1d6b45?style=flat-square">
</p>

> The images and sample documents here use a **fictional agency ("Example Agency")** and **invented sample wording**. The tool is built around a real letting agency's own documents, which are not shown.

---

## The problem

Letting agencies make the same few documents every day: tenancy agreements, management agreements, invoices. Usually that means copying details out of an email into a Word file, again and again. The mistakes are the quiet kind:

- a **deposit above the legal limit** that nobody noticed until after signature,
- an amount in figures that **doesn't match the amount in words**,
- the same address **typed three times and spelt two ways**,
- a signature block **missing for the second tenant**, a blank nobody saw,
- **invoice numbers** that clash, or an invoice that looks different every month,
- and **no record** of what was sent, to whom, when.

## What this does about it

Type each fact **once**. The studio checks it, writes it into the agency's own wording everywhere it belongs, and hands back a finished PDF. It refuses to produce a document that fails a check, and it keeps a private log of everything it made.

| | |
|---|---|
| **Tenancy agreement** | Joint tenants, special conditions, optional parking and a third-party deposit payer. The deposit is checked against the legal cap as you type. |
| **Management agreement** | Landlord, property, dates, management fee and repair limit, plus any special conditions a landlord asks for. |
| **Invoice** | Any number of charges, each with its own price, quantity and total. It builds up **live beside the form**, and gets the next number automatically. Rent, deposits, management fees, repairs, or anything else. |
| **Records** | Every document made, searchable. Open one again to change a detail and re-issue it, re-download an invoice, copy it for next month, or void it. |

## See it work

### It stops mistakes before they exist

<img src="images/form-validation.png" alt="A deposit above the legal limit turns the field red and shows the legal maximum, with a one-click fix" width="880">

Missing details, impossible dates, malformed emails and a deposit over the legal limit are caught as you type. The page says exactly what to fix, shows the legal maximum for that rent, and offers it in one click. Amounts are written out in words from the figures, so they can never disagree.

### Invoices that look like invoices while you write them

<img src="images/form-invoice.png" alt="The invoice form on the left and a live preview of the finished invoice page on the right" width="880">

The preview on the right is not a mock-up. It is drawn from the **same layout the PDF is made from**, so what you see while typing is exactly what the PDF contains, down to the wrapping of a long address. Headings, a note, the property block and the bank details are all optional, so the same form covers an unusual invoice as easily as a monthly rent invoice.

### Done in one step, and remembered

<img src="images/form-done.png" alt="The Create contract button and a confirmation that the PDF was downloaded and added to Records" width="880">

### Everything made, in one place

<img src="images/records.png" alt="The Records list showing invoices, a management agreement and a tenancy agreement, each with actions" width="880">

Search by name, property or invoice number. Agreements can be opened again with every detail filled back in. Invoices can be re-downloaded, copied forward a month, or voided. **A voided invoice number is never reused**, and an invoice can never be deleted.

### The documents it produces

<img src="images/pdf-overview.png" alt="A finished tenancy agreement page, management agreement page and invoice page" width="880">

Each is a clean PDF in the agency's own typeface and colours: a full-page branded cover, numbered clauses with hanging indents, signature blocks, page numbers. No Word file is produced, so nothing shifts between programs and there is no loose editable copy.

<details>
<summary>Every page of each sample</summary>

**Tenancy agreement**<br>
<img src="images/pdf-tenancy.png" alt="Sample tenancy agreement: cover and two pages" width="880">

**Management agreement**<br>
<img src="images/pdf-management.png" alt="Sample management agreement: cover and one page" width="640">

**Invoice**<br>
<img src="images/pdf-invoice.png" alt="Sample invoice: cover and the invoice page" width="640">
</details>

<details>
<summary>More screens: the start page and the management agreement</summary>

<img src="images/form-start.png" alt="The tenancy form, empty, with the four tabs: Tenancy, Management, Invoice, Records" width="880">

<img src="images/form-management.png" alt="The management agreement form: property, fee and repair limit, landlord, special conditions" width="880">
</details>

### On a phone, and in the dark

<img src="images/mobile.png" alt="The studio on a phone: the form and the records list" width="440"> <img src="images/dark-invoice.png" alt="The invoice form in dark mode" width="440">

---

## How it fits together

```mermaid
flowchart LR
    A["One form<br/>tenancy · management · invoice"] --> B{"Checks"}
    B -->|something is wrong| C["Says exactly<br/>what to fix"]
    B -->|all clear| D["Fill in the agency's<br/>own wording"]
    D --> E["PDF made in<br/>the browser"]
    E --> F["Download"]
    E --> G[("Private log:<br/>details only, never the PDFs")]
    G --> H["Records: search, open again,<br/>re-download, void"]
    G --> I["Running invoice numbers"]
    I --> A
```

## Design choices

- **Refuse rather than warn.** A document that fails a check is not created. Fixing the form is quicker than finding the mistake after signature.
- **The agency's wording is the product.** The tool never rewrites or "improves" an agreement. It guarantees that what is typed in ends up in the right places, once, correctly.
- **As few steps as possible.** One page, one form, one button. The landlord's details are remembered for next time.
- **One layout, two outputs.** The live invoice preview and the PDF are drawn from the same instructions, so they cannot drift apart.
- **Numbers you can trust.** Each invoice number is taken and saved in a single step, so two invoices made at the same moment can never share one, and a cancelled number is never handed out again.
- **Details only.** The log keeps the facts, never the PDFs. Any document can be made again exactly, in a second.
- **Private by default.** Everything sits behind a login. The agreement templates and the log are never served to anyone who is not signed in, and bank details are kept out of the code entirely.

## Quality

- **70 automated tests** cover the checks, the amounts in words, the filling of every blank, the layout of every PDF, the invoice numbering (including ten invoices made at once), the log, and the access control.
- One test confirms that, against the agency's original document, **only the blanks change**.
- The PDFs reproduce the agency's own hand-made layout page for page, and the invoice matches the agency's previous invoice design (measured from it, down to the letter spacing).

## Status

Built for a real letting agency and used for its paperwork. This repository is a showcase: it describes the project and shows it working, and does not include the code.

## My role

I owned the product end to end: the brief, the legal and business rules (deposit cap, numbering, what a landlord can ask to change), the information design of the forms, the layout of the documents, the testing, and the deployment.

The code was written with an AI coding assistant (Claude) under my direction. I set the architecture (checks first, the agency's own wording untouched, details-only records, one layout for preview and PDF), reviewed and corrected the output, and sent work back until it matched the documents the agency already used.

## Licence

All rights reserved. The text and images here may be shared with attribution for the purpose of reviewing this project.

## Contact

Interested in the tool, or a similar build for your own documents? Get in touch through my GitHub profile: [github.com/DadoCode](https://github.com/DadoCode).
