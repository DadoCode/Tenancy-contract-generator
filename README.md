# Tenancy Agreement Studio

**One page, one form, one button.** Enter a tenancy's details once, and get a finished, checked agreement as a PDF in about a second.

![Demo: from an empty form to a finished PDF](images/demo.gif)

> The demo uses a fictional agency and a short sample contract. The tool is built around a real letting agency's own agreement, and that agreement is not shown here.

---

## The problem

Tenancy agreements are usually produced by copying details from an email into a Word template. The mistakes are quiet ones: a deposit above the legal limit, the same address typed three times and spelt two ways, an amount in figures that doesn't match the amount in words, a signature block left out for the second tenant, a blank nobody noticed. The document also looks different depending on who opens it and in what program.

## What it does

- **Asks for each fact once.** A typical agreement has about 18 blanks, but only nine distinct facts: property, start date, rent, deposit, tenants, landlord. Every blank is filled from those nine.
- **Checks before it creates anything.** Missing details, impossible dates, malformed emails and a deposit over the legal limit are caught as you type. The page tells you exactly what to fix, and it refuses to produce a contract that fails a check.
- **Writes amounts in words.** "£1,500.00 (one thousand five hundred pounds)": the words are generated from the figures, so they cannot disagree.
- **Handles real-world variations.** One tenant or several, each with their own signature line. Special conditions, numbered in place. Optional parking and a third-party payer.
- **Produces a PDF that always looks the same.** A full-bleed cover, a title page, numbered clauses with hanging indents, lists, signature pages and page numbers, in the agency's own typeface and colours. No Word file, so nothing shifts between programs and there is no loose editable copy.
- **Keeps the agency's own wording.** Only the blanks change. The contract text is whatever the agency's solicitor approved.

## See it

| Fill in the facts once | Checked as you type |
|---|---|
| ![Empty form](images/form-start.png) | ![Deposit over the legal limit, with the maximum shown](images/form-validation.png) |
| **Any number of tenants** | **One click, one PDF** |
| ![Two tenants](images/form-tenants.png) | ![PDF downloaded](images/form-done.png) |

**The contract it produces**

![The sample contract, page by page](images/pdf-overview.png)

| Cover | Particulars | Clauses | Signatures |
|---|---|---|---|
| ![Cover](images/pdf-cover.png) | ![Particulars](images/pdf-particulars.png) | ![Clauses](images/pdf-clauses.png) | ![Signatures](images/pdf-signatures.png) |

## How it fits together

```mermaid
flowchart LR
    A["The form<br/>9 facts, entered once"] --> B["Checks"]
    B -->|something is wrong| C["Tells you exactly what"]
    B -->|all clear| D["Fill the agency's contract"]
    D --> E["Draw the PDF"]
    E --> F["Download"]
```

Everything happens in the browser. Nothing you type is sent anywhere, and nothing is stored.

## Design choices

- **Refuse rather than warn.** A contract that fails a check is not created. Fixing the form is quicker than finding the mistake after signature.
- **The agency's contract is the product.** The tool does not rewrite or "improve" the agreement. It guarantees that what is typed in ends up in the right places, once, correctly.
- **As few steps as possible.** One page. Nothing to save, no accounts to manage, no preview step to click through. The landlord's details are remembered for next time.
- **Private by default.** The live version sits behind a login, and the agreement template is never served to anyone who is not signed in.

## Quality

- Automated tests cover the checks, the amounts in words, the filling of every blank, the layout of the PDF and the access control.
- One test confirms that, against the agency's original document, only the blanks change.
- The PDF reproduces the pagination of the agency's own hand-made version page for page, to within a line or two.

## Status

Built for a real letting agency as a private tool. This repository is a showcase: it describes the project and shows it working, and does not include the code.

## Licence

All rights reserved. The text and images here may be shared with attribution for the purpose of reviewing this project.

## Contact

Interested in the tool, or a similar build for your own documents? Get in touch through my GitHub profile: [github.com/DadoCode](https://github.com/DadoCode).
