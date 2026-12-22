# Sprint 3 Project: Al Nour Invoice Robot on REFramework (starter)

All data here is fictional. Do not add real vendor, invoice or personal data.

## Folders
- `Input/Invoices/` the 12 December invoices, INV-4101.pdf to INV-4112.pdf. Two layouts:
  - Layout A: `Invoice No: INV-4101`, `Date: 01/12/2026`, `Total: 10,000.00 EGP`
  - Layout B: `Invoice #INV-4102`, `Issued on 02/12/2026`, `Amount Due - EGP 6,450.00`
  - One file is damaged on purpose. Your robot must not stop because of it.
- `Data/Vendors.xlsx` the approved vendors. Only rows with Active = Yes count.
- `Data/Invoices_Register.xlsx` the register (it stands in for the ERP). Header row only: the performer appends one row per posted invoice.
- `Tests/Test_CheckInvoiceRules.xlsx` 8 rows for the data-driven test case of CheckInvoiceRules.xaml. RegisterInvoiceNos is a list separated by `;`.

## Suggested repository layout
```
AlNour_InvoiceDispatcher/   (process project)
AlNour_InvoicePerformer/    (REFramework template; CheckInvoiceRules.xaml and its test cases live here)
Input/  Data/  Tests/       (from this starter)
README.md                   (repository link, team members and roles)
```

## Config.xlsx rows to add in the performer
| Sheet | Name | Value |
|---|---|---|
| Settings | OrchestratorQueueName | AlNour_Invoices |
| Settings | InvoicesFolder | Input\Invoices |
| Settings | RegisterPath | Data\Invoices_Register.xlsx |
| Settings | VendorsPath | Data\Vendors.xlsx |
| Settings | ApprovalLimit | 50000 |
| Constants | MaxRetryNumber | 0 (the queue retries: set Max # retries = 2 on the queue) |

## Orchestrator
Use the Automation Cloud Community tenant (free). The team lead creates the queue AlNour_Invoices with
Enforce unique references = Yes and Max # retries = 2, and invites the team.
