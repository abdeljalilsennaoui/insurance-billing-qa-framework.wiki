# Insurance Billing QA Framework

End-to-end QA automation for a simulated insurance billing platform — customers, policies, invoices and
payments — built as portfolio work for a test automation role.

**[Repository](https://github.com/abdeljalilsennaoui/insurance-billing-qa-framework)** ·
**[Test execution report](Test-Report)** ·
**[Running the suites](Running-the-Suites)**

---

## What is here

The repository contains two halves, deliberately kept apart:

- **The system under test** — a Spring Boot 3 application with a REST API, a contract-first SOAP
  endpoint and a server-rendered invoice console.
- **The QA automation** — API, UI, BDD, smoke and performance suites that exercise it the way a test
  automation engineer would exercise a real billing platform.

The automation modules have **no dependency on the application's code**. They test the published HTTP
contract and the rendered DOM, not shared classes. If both sides shared an enum, renaming a constant
would change the test and the application together, and the suite would stay green while the contract
silently broke.

## The numbers

| | |
|---|---|
| Automated tests | **171**, all passing — [see the report](Test-Report) |
| Test levels | domain unit, application integration, API, UI, BDD, smoke, performance |
| Line coverage | **99.0%** full-stack · 88.9% branch, quality gate passing — [how that is measured](Coverage-and-Quality) |
| Defects found and fixed | **12**, each with steps and a fixing commit — [log](Defect-Log) |
| CI | six jobs on every pull request — [pipeline](CI-CD) |

## Start here

| If you want to… | Read |
|---|---|
| See what the application looks like and what a run produces | **[Test report](Test-Report)** — screenshots and measured results |
| Run it yourself | **[Running the suites](Running-the-Suites)** |
| Understand why the framework is built this way | **[Test strategy](Test-Strategy)** |
| Know what coverage actually proves here | **[Coverage and quality](Coverage-and-Quality)** |
| See what broke and how it was found | **[Defect log](Defect-Log)** |
| Look at the pipeline | **[CI and CD](CI-CD)** |

## A note on this wiki

The repository is the source of truth. These pages are a guided tour with the reasoning summarised;
every one of them links to the file in the repository that holds the full version, and that file is the
one kept up to date. The [test report](Test-Report) is the exception — it is a record of one run at one
point in time, so it does not drift, it ages.
