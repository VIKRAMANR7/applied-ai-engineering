# Automated governance for AI coding agents

*AI Digest · Software engineering*

Imagine ordering dinner on a food delivery app. You tap **Place order** once. The screen spins for a few seconds, then shows a confirmation. Ten minutes later, the restaurant calls.

> “We received two identical orders from you. Should we prepare both?”

You saw one confirmation. The kitchen received two orders. How could a developer test the checkout screen, see everything working and still miss this bug?

## How a reasonable request leads to a duplicate order

Customers have complained that the checkout screen sometimes freezes on slow connections. A developer gives an **AI coding agent** a task.

> If the app times out while placing an order, retry automatically so the customer doesn't have to start again.

A coding agent can inspect the project, change several files and run tests. In this example, it adds a retry and writes a test that checks whether the customer eventually sees a confirmation. The test passes.

Here’s what that test misses.

1. The app sends the order to the server.
2. The server saves order **#481** and sends it to the restaurant.
3. The confirmation gets lost on the way back. The app stops waiting. This is a **timeout**.
4. The app sends the order again. The server treats it as a new purchase and creates **#482**.
5. The app receives the second confirmation and displays it.

**A timeout tells us the app didn’t receive an answer in time. The order may already have gone through.**

## Output versus outcome

| Question | Evidence | Verdict |
|---|---|---|
| Did the agent add the requested retry? | The code sends a second request after a timeout. | Pass |
| Did the customer see a confirmation? | The screen displays order #482. | Pass |
| Did the customer get the intended outcome? | The kitchen received both #481 and #482 for one purchase. | Fail |

The original instruction told the agent **how to retry**. It left out the most important rule.

> One checkout should create one order, even if the app sends the request more than once. A customer should still be able to place a second identical order deliberately.

That rule gives the developer and the agent a shared definition of success.

## How to make a retry safe

Think of a restaurant order slip. If the waiter brings the kitchen a second copy of slip #481, the chef can recognise it as a copy. If another customer orders the same meal, their slip has a different number.

An app can use a similar idea. Before sending the first request, it creates a unique reference for that checkout. Every retry carries the same reference. The server enforces a rule that only one order can exist for that reference, even when two requests arrive together.

If the order already exists, the server returns the original order number. A deliberate new purchase gets a fresh reference.

Engineers call this property **idempotency**. Repeating the same operation has the same intended effect as performing it once. In this case, the app can send two requests while the kitchen receives one order. The system also needs to prevent duplicate kitchen tickets when it forwards the order.

## Where automated governance comes in

**Governance** defines what the agent may change, what evidence a reviewer needs and who can approve the release. **Automated governance** turns repeatable rules into checks the development team can enforce.

For example, the team can require a test that simulates a lost confirmation. If one checkout creates two orders, the check fails and blocks the change from merging into the main branch.

The retry logic fixes this particular bug. The required check protects future changes, whoever writes them.

### What I would test

Use a test environment with a simulated restaurant. Each row describes an independent scenario and its expected result.

| Scenario | Expected result |
|---|---|
| The order goes through normally. | One order and one kitchen ticket. |
| The first request never reaches the server. The retry succeeds. | One order and one kitchen ticket. |
| The server saves the order, but the confirmation is lost. | The retry returns the original order number. The kitchen receives one ticket. |
| Two requests for the same checkout arrive together. | One order and one kitchen ticket. |
| The customer deliberately places the same order again. | Two distinct order numbers and two kitchen tickets. |

The last case rules out a tempting shortcut. Blocking every matching order for five minutes could stop someone from ordering another meal for a friend.

Run the lost-confirmation test against the faulty version first. Check that it catches the duplicate, then run it again after the fix. Keep it as a **regression test** so the team knows if the bug returns.

## From the first instruction to release

The **software development life cycle (SDLC)** covers everything from defining a change to maintaining it after release. Here’s how the checks fit into that process.

| Stage | What the team checks |
|---|---|
| Planning | Agree on what counts as a retry and what counts as a new purchase. |
| Coding | Limit the agent’s access to what it needs. Review changes outside the checkout flow. |
| Testing | Check individual functions, build the app, run security checks and simulate the full order journey. |
| Review | Read the code and tests together. Verify that the test actually loses the confirmation *after* the order is saved. |
| Release | Monitor duplicate orders and missing kitchen tickets. Decide when to pause the rollout and restore the previous version. |

**Continuous integration (CI)** can run these checks whenever developers push code or update a pull request. A failure gives the developer a specific case to investigate while the change is still fresh.

As coding agents take on more work, teams can automate routine checks and spend their review time on questions that need judgement. In this example, a reviewer has to decide whether the tests reflect what a customer meant to do.

## My takeaway

Before approving an AI-generated change, I would ask one question.

> If the screen looked perfect, where else would I look for evidence that the feature worked?

For a food delivery app, I would follow the order all the way to the kitchen.

## Quick glossary

- **Guardrail** — A limit or check that prevents an unwanted action or flags it for review.
- **Acceptance criterion** — An observable condition that a change must meet.
- **Unit test** — A check of one small part of a program in isolation.
- **Regression test** — A check that catches the return of a previously fixed problem.
- **Pull request (PR)** — A proposal to review and merge a set of code changes.
