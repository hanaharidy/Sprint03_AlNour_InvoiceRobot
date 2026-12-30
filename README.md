# Al Nour Invoice Robot

A UiPath solution built on REFramework that processes supplier invoices for Al Nour. It reads PDF invoices, checks them against business rules and adds the accepted ones to the invoice register.

All data in this project is fictional.

Repository: https://github.com/hanaharidy/Sprint03_AlNour_InvoiceRobot

## Team

| Member | Role |
|---|---|
| Hana Tarek Abdelhalim Ibrahim Haridy | Team leader: project design, register verification, framework work, code review and testing |
| Mahmoud Yassin El-Sayed Ahmed Mahmoud | Performer framework developer |
| Ahmed Mohamed Fadlya | Business rules and testing developer |
| Mazen Ahmed | Dispatcher developer |
| Akram Ahmed Mohamed El Sayed Gad | Invoice reading developer |
| Bassel Wael Kmal Zaki | Vendor list and register developer |

## How it works

1. **Dispatcher** reads the PDF files in `Input/Invoices` and adds one queue item for each file. The file name is the unique reference, so running it again does not create duplicates.
2. **Performer** takes the items one by one, reads the invoice, checks the rules and updates the register.
3. At the end of the run, the performer checks the register and writes a summary to the log.

## Business rules

| Case | Result |
|---|---|
| Total is missing | Rejected (business exception) |
| Vendor is not on the approved list | Rejected (business exception) |
| Invoice number is already in the register | Rejected (business exception) |
| Total is above 50,000 EGP | Added to the register as "Needs approval" |
| All checks pass | Added to the register as "OK" |

A damaged file is treated as a system exception. The queue retries it, the robot takes a screenshot, and the other invoices are still processed.

## Folders

| Folder | Content |
|---|---|
| `AlNour_InvoiceDispatcher/` | Dispatcher project |
| `AlNour_InvoicePerformer/` | Performer project and test cases |
| `Input/Invoices/` | The 12 invoice files |
| `Data/` | Approved vendors and the invoice register |
| `Tests/` | Test data for the business rules |

## Setup

1. Use UiPath Studio 2027.0 and connect it to Orchestrator.
2. Create a queue named `AlNour_Invoices` with **Enforce unique references** turned on, **Auto retry** turned on and **Max # of retries** set to 2.
3. Open each project and let Studio restore the packages.

Settings are kept in `Data/Config.json` for the dispatcher and `Data/Config.xlsx` for the performer. All paths are relative to the repository folder.

## How to run

1. Make sure the register has only its header row.
2. Run the dispatcher.
3. Run the performer.

## Expected results

| Item | Result |
|---|---|
| Queue items added by the dispatcher | 12 |
| Successful | 8 (including 1 that needs approval) |
| Business exceptions | 3 |
| System exceptions | 1 invoice, tried 3 times |
| Register rows | 8 |
| Register total | 132,550.00 EGP |

A second run of both projects adds no new queue items and no new register rows.

## Failure handling

| Problem | What the robot does |
|---|---|
| Damaged invoice file | Takes a screenshot, the queue retries it, and the other invoices are still processed |
| Register file is open in Excel | Writes no rows and stops after 3 system errors in a row. The other invoices stay in the queue |
| Orchestrator cannot be reached | Tries twice to get an item, logs the error and marks the job as failed |

The robot captures the screen at the moment of failure. Studio's Output panel can lag behind, so a screenshot may show earlier lines. The log export lists all three tries with times.

## Submitted files

- `Invoices_Register.xlsx` (top folder): the filled register from the final run. The one in `Data/` is the empty starting copy.
- `Evidence/queue_statuses.png`: queue items and their final statuses
- `Evidence/test_explorer.png`: test results
- `Evidence/logs_by_InvoiceFile.csv`: run logs for each invoice
- `Evidence/INV-4107_try1.png` to `try3.png`: screenshots taken at each of the three tries of the damaged file
- `Evidence/analyzer_dispatcher.png` and `analyzer_performer.png`: Workflow Analyzer results

Analyzer: 0 errors. The warnings are the test argument names (they match the test data columns), one nested If in the rule order, and the Automation Hub URL rule.

## Tests

Open the performer project, open **Test Explorer** and click **Run All**. There are 9 tests: 8 data-driven rows and one case for a total just over the approval limit.
