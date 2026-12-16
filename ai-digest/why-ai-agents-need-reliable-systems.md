Why AI Agents Need Reliable Systems
AI Digest · Fault tolerance and recovery
“I’ve moved. Please update my saved address and redirect the parcel arriving tomorrow.”

An AI shopping assistant updates your address in the retailer’s system. It then asks the courier to redirect your parcel. Ten seconds later, the assistant is still waiting for a reply.

Which address is on tomorrow’s delivery route?

The retailer can confirm where future orders should go. The courier controls the parcel already on its way. Changing one record doesn’t automatically change the other.

When the assistant stops waiting for a reply, the request has timed out. Perhaps the request never reached the courier. Perhaps it’s still in the queue. Or the courier may have changed the address just before the connection dropped.

A reliable assistant can give you a useful answer even while the outcome is uncertain.
“I’ve updated your saved address. I’m still waiting for the courier to confirm where tomorrow’s parcel will go. Your request number is R42.”

The assistant understood the instruction. Now the software behind it has to find out what actually happened.
1. Fault tolerance keeps essential services running
Imagine a supermarket with six checkout counters. If the card reader at one counter fails, customers can pay at another. If every counter uses the same payment network and that network goes down, changing queues won’t help.

Fault tolerance is the ability to keep a service working when part of the system fails. The first step is to identify what failed and which parts can still operate.
Failure	How the system can respond
A request to check delivery status times out.	Wait briefly and try the lookup again. Limit the number of attempts.
The program handling the request crashes.	Let another instance of the program take over using saved progress.
The courier’s service goes offline.	Keep account updates available and tell customers which delivery changes remain unconfirmed.


Repeated requests can overwhelm a service that is already struggling. Gradually increasing the wait between attempts is called backoff.

There’s also a difference between checking an order and placing an order. Repeating a lookup usually just reads the record again. Repeating a purchase could create a second order.
2. Safe recovery starts with the last confirmed step
Imagine taking over a support case from a colleague. Their note says, “Called the courier.” Would you tell the customer that the parcel has been redirected?

An AI agent faces the same problem when it resumes an interrupted task. A checkpoint is a saved record of progress that the system can retrieve after a crash. Here’s what it might contain for request R42.
Step	Last recorded status
1. Verify the customer’s identity and permission to change the address	Verified
2. Update the saved address	Confirmed by the retailer
3. Ask the courier to redirect the parcel	R42 sent. No reply received.
4. Verify the new delivery destination	Pending
5. Send the customer a final update	Pending


The courier could have redirected the parcel just before the crash. Starting again at step three could repeat an action. Skipping to step five could give the customer a false confirmation.

The next step is reconciliation. The agent compares its saved progress with the courier’s record. If the courier supports tracking by request number, the agent can look up R42.
```mermaid
flowchart TD
    A["Check R42 with the courier"] --> B{"What does the record show?"}
    B -->|Completed| C["Verify the new address before confirming"]
    B -->|Pending| D["Check again before the deadline"]
    B -->|Declined| E["Explain the reason and available options"]
    B -->|Unclear| F["Ask a support specialist to investigate"]
```
When should the agent undo earlier work?
Even if the courier declines the redirect, the customer still wants future orders sent to the new address. Undoing the account update would make the situation worse.

Now imagine a travel agent arranging a journey with two flights. The customer only wants the trip if both flights are available. The agent temporarily holds a seat on the first flight, then discovers that the connecting flight is full. If the booking rules allow it, the agent releases the first seat.

That corrective action is called compensation. The customer’s original goal determines which steps to keep and which to reverse.
3. Workload isolation stops one job from delaying everyone else
An insurance company uses the same database for two tasks. Customers check the status of their claims, while an AI agent analyses thousands of pages of supporting documents.

Suppose the application has 20 connections to the database. If the document analysis uses all 20, a customer who wants a one-line status update has to wait.

Think of a bank that reserves one counter for quick enquiries. Even when a business customer brings in hundreds of cheques, someone can still help you check your balance.

Workload isolation protects capacity for different types of work. Here’s one way the insurer could divide those 20 connections.
Task	Database connections
Background document analysis	Up to 15
Customer enquiries	5 reserved


The documents may take longer to process, but customers can still check their claims. If both tasks also compete for memory or access to the same AI model, the team may need to set limits there too.
4. An agent can repeat an action through a different tool
Banks and airlines have used mainframes for decades to process payments and reservations. When a connection drops, the same question comes up in both industries. Did the transaction go through?

An AI agent introduces another complication. It can choose a different way to complete the same task.

Suppose a customer requests a ₹500 refund on a ₹2,000 order. The agent submits the refund, but the request times out. The agent sees no refund in the order history yet, so it issues another ₹500 refund through the customer support dashboard.

If both requests succeed, the customer receives ₹1,000 for a ₹500 refund request.

Payment services such as Stripe support an idempotency key. This is a unique reference that helps the service recognise a repeated request. When the agent retries with the same key and the same details, the service can recognise the original refund. A different tool that generates a new key may create a separate refund.

The application should link both tools to the original refund request. If it cannot establish whether the first refund succeeded, it should pause further attempts and ask a person to investigate.
5. Tracing helps a person take over
A trace connects the steps a system took while handling a request. It helps a reviewer reconstruct events without guessing what the agent did.

In the parcel example, each record answers a different question.
Record	Question	Example
Trace	What did the agent try?	It contacted the courier and waited ten seconds for a reply.
Checkpoint	What work remains?	The saved address is up to date. R42 still needs verification.
Courier record	What did the courier do?	The courier redirected the parcel to the new address.


If the delivery deadline is close and R42 is still unresolved, the agent should pass the reference, the last confirmed step and the deadline to a support specialist. This is escalation.

Sometimes the agent needs the customer’s approval instead. If the courier quotes an extra ₹150 for the redirect, the assistant should explain the fee and ask the customer to approve it before proceeding.
What reliability looks like to a customer
Resilience is how well a system handles disruption and recovers. Availability is how often people can use a service when they need it.

The chat window could work perfectly all day while the courier’s redirection service is offline. To see what customers actually experience, I’d track two things separately.
- Service availability — How often did the redirection service return a valid response within the promised time?
- Task success — What percentage of eligible requests resulted in a confirmed address change before dispatch?
For example, a courier can respond immediately and decline a request because the van has already left. The service was available. The customer still needs another way to collect the parcel.
My takeaway
When an agent stops halfway through a task, I’d ask three questions before letting it continue.
1. What has already changed?
2. Which record can confirm it?
3. What could happen if the agent repeats the last action?
For tomorrow’s parcel, I’d check the address on the courier’s delivery route. That’s the address the driver will use.
