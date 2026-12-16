# What Is Legacy Code? How AI Helps Modernise Legacy Systems

*AI Digest · Software engineering*

Imagine a shop in Madurai that places two orders with a Chennai distributor, one in the morning and another after lunch. The warehouse packs both orders into a single shipment.

Under the old billing system, the shop pays **₹120** for delivery. After a software upgrade, it pays **₹240**.

The delivery rate hasn’t changed. The new software calculates ₹120 correctly every time it runs. So where did the extra charge come from?

## The business rule nobody wrote down

Imagine booking a taxi to the airport. You carry two suitcases. The driver charges for one trip. If an app creates a separate booking for every suitcase, the fare for each trip could be perfectly accurate and the total bill would still be wrong.

In our distributor example, the agreement is simple. **The shop pays for each shipment, however many orders it contains.**

The old system processes the day’s records together in a **batch**. A warehouse program groups orders into shipments before the billing program calculates delivery fees. The billing program receives one record and charges ₹120.

The new system uses **event-driven processing**. Each time something happens, such as a customer placing an order, the system can immediately start the next task. The new billing program charges ₹120 in the morning and another ₹120 after lunch, before the warehouse has decided how many shipments to send.

| What the software counts | Old system | First attempt at modernisation |
|---|---:|---:|
| Orders received | 2 | 2 |
| Shipments dispatched | 1 | 1 |
| Delivery charges added | 1 | 2 |
| Delivery fee on the invoice | ₹120 | ₹240 |

The team could translate every line of the billing program correctly and still introduce this bug. The missing rule lived in **which records reached the program and when**.

## What makes code “legacy”?

**Legacy code** is existing software that an organisation still relies on but finds difficult or risky to change. A **legacy system** also includes the databases, scheduled jobs, files, infrastructure and operating procedures that make the code work.

Age is a clue, but a poor test on its own. A well-tested program written decades ago can be easier to change than a Python application written last year with no tests or documentation.

For example, **COBOL** is a programming language widely used in business applications. A **mainframe** is a computer system designed to handle demanding workloads such as large volumes of transactions. A team might update a COBOL program and keep it on the same mainframe.

The warning signs are more practical.

- **Knowledge gaps.** Only one person remembers why the warehouse job must finish before billing starts. If that person leaves, the code may become the team’s only record of the rule.
- **Hidden dependencies.** A small change to a shared file affects invoicing, returns and accounting.
- **Missing tests.** The team has no quick way to check whether yesterday’s correct invoices would still be correct today.
- **Unsupported components.** A library or operating system no longer receives security fixes, making maintenance more difficult.

Suppose the team once skipped writing tests to meet a deadline. Now every change requires days of manual checks. That recurring cost of an earlier shortcut is an example of **technical debt**.

## Where AI helps

A developer investigating the extra ₹120 could begin with a simple question.

> Which program creates the records that billing reads, and what does one record represent?

A **large language model (LLM)** can explain unfamiliar code, suggest what a field means and draft tests. An **AI coding agent** can use tools to follow that question across files, inspect job schedules, run tests and revise a proposed change.

| Task | What AI can help with | What the team should verify |
|---|---|---|
| Understand the system | Summarise the billing program and trace its inputs. | Does each record represent an order, a parcel or a shipment? |
| Plan the migration | Identify the programs that create and consume shipment records. | Are any overnight jobs or manual steps missing from the diagram? |
| Translate the code | Draft a Java version of the COBOL billing routine. | Does it preserve the agreed fee rules and handle missing data correctly? |
| Test and document | Compare sample invoices and draft an explanation of each difference. | Which differences are defects, and which are approved policy changes? |

IBM’s watsonx Code Assistant for Z illustrates this approach. It can explain COBOL programs, help transform selected code into Java and generate tests to compare behaviour.

There’s a limit to what the model can infer. If it sees only the billing routine, it may have no way to discover that the warehouse combines orders. Asking it to generate more tests from the same incomplete information can reinforce the original mistake. A language change also leaves other risks untouched. For instance, if an old report exposes private customer details, a faithful translation could reproduce that flaw.

## How I would modernise the billing system

I’d start by asking the warehouse team and the billing team to walk me through one combined shipment and one split shipment. Then I’d make three decisions.

| Area | Decision |
|---|---|
| **Architecture** | Trigger the delivery charge when the warehouse confirms a shipment. Use the shipment ID to prevent a repeated notification from creating another charge. |
| **Technology** | Keep the existing warehouse system while testing a replacement billing component. Decide separately whether a new language or cloud platform is worth the cost. |
| **Development process** | Run automated invoice comparisons on every change. Require a reviewer to investigate unexplained differences before release. |

The system can still respond immediately to **order received** by sending an acknowledgement. It should wait for **shipment dispatched** before adding the fee.

### Test the rule from both directions

For this example, assume the agreed rate is ₹120 per shipment. Here’s the test plan I’d use.

| Test case | Expected delivery fee |
|---|---:|
| Two orders travel together in one shipment. | ₹120 |
| One order is split into two shipments. | ₹240 |
| The warehouse sends the same shipment notification twice. | ₹120 |
| The customer cancels the order before dispatch. | ₹0 |

The second case catches a tempting shortcut. Charging each customer only once a day would fix the original overcharge but undercharge a customer who receives two separate shipments that day.

### Replace one part at a time

During a trial, I’d let the old system issue the real invoices while the new one processes copies of the same shipment records without charging anyone. I’d compare the two sets of invoices line by line. This is called **shadow testing**.

A difference deserves investigation. The old system may contain a bug that customers have worked around for years. The team should check disputed results against the agreed business rule before deciding which version is correct.

Once the results are consistent, the team can move a small group of customers to the new billing system, monitor their invoices and keep a way to switch back without billing anyone twice. Other parts of the application can continue running unchanged. A team can use this gradual approach even when billing, stock management and order processing currently run together in a single application, often called a **monolith**.

## My takeaway

Before asking an AI agent to rewrite a piece of software, I’d ask it to trace one real business transaction from start to finish.

The question that would have prevented the extra ₹120 is simple.

**Are we charging for the order or for the shipment?**
