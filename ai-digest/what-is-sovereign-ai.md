What Is Sovereign AI? Who Controls Your Data, Models and AI Agents?
AI Digest · AI infrastructure and governance

A bank in Chennai receives a notice from its artificial intelligence (AI) provider. In three months, the model behind its customer support assistant will stop accepting requests.

The bank still has every customer record. Its staff can still sign in. No information has leaked. Yet the team can’t say whether customers will be able to report a disputed payment through the app on the day the model disappears.

What does the bank actually control?

The bank is fictional. The three-month deadline comes from a real example. On 14 April 2025, OpenAI announced it would retire GPT-4.5 Preview from its application programming interface (API) on 14 July 2025.

An API is a way for one program to request a service from another. A banking app could use an API to send a question to a model and receive a reply.

OpenAI recommended GPT-4.1 as a replacement. Developers still had to check whether it would work in their own applications.
What does sovereignty mean in AI?
AI sovereignty is the ability of an organisation or country to make and enforce decisions about how its AI systems operate. Those decisions include which data the system may use, which models run, who operates the computers and what actions the software can take.

IBM uses sovereign AI to describe the systems and resources that make this control possible. The two terms often appear interchangeably.

Consider a customer who writes to the bank.
I bought one pair of shoes for ₹2,400. Why are there two charges of ₹2,400 on my statement?

Data sovereignty asks which authorities and laws govern the customer’s records. Data residency tells us where the records are stored. Even if the bank has settled both questions, it still needs to know who can change the model, whether the assistant can move money and how customers can get help if the provider stops serving requests.
A country and a bank have different decisions to make
At a national level, one question is whether local researchers and businesses can obtain the computing power needed to build and run AI. In March 2025, India launched the IndiaAI Compute Portal. Eligible users, including researchers and start-ups, can apply for access to computing resources without buying all the equipment themselves.

That addresses one part of national AI sovereignty. It says little about who controls a particular bank’s software. The bank needs to examine its own contracts, technology and day-to-day operations.
Who chooses the model, and who runs it?
A model is the part of this AI system that learns patterns from examples. That learning process is called training. Here, a large language model (LLM) uses patterns learnt from text to interpret the customer’s question and draft a reply. The bank’s app supplies the transaction details.

The bank has two decisions to make.
Decision	What it means for the bank
Can we obtain a copy of the model?	An open-weight model makes its weights available to download. These are the numerical values the model learnt during training. The licence sets the terms for using or modifying them.
Who operates the model?	With a managed service, a provider runs it. With self-hosting, the bank’s engineers run it on computers they own or rent.


A provider can run an open-weight model for the bank. If the bank later takes over, it will need the right licence, compatible software, enough computing power and people who can maintain it.

With a proprietary model, the owner reserves certain rights. It may offer access only through an API. Paying for that service gives the bank no copy it can keep running after the service ends. Some downloadable models also carry restrictions, so it pays to read the licence.

Open source goes further than a download. Under the Open Source Initiative’s definition, people must have the freedom to use, study, modify and share the AI system. That requires access to code and information about the training data as well as the weights.
Why switching can be difficult
Replacing a model and leaving a provider are different jobs. Suppose the assistant uses the provider’s search service to find the bank’s dispute policy. The bank has the documents, but the provider also stores the search settings, conversation history and instructions the assistant uses.

Switching to another model from the same provider might leave that search service untouched. Moving to another provider could mean rebuilding it.

Vendor lock-in is the difficulty or expense of leaving a supplier because the system depends on its particular services. Portability is how easily the bank can move the model or application to another environment.

Before signing a contract, the bank could ask how much notice it will get before a model is retired and which records it can export. Then it could try rebuilding the search on another service. Does the assistant still find the right policy for a ₹2,400 card payment? That test tells the bank more about portability than an export button alone.
Where does the AI actually run?
Inference is the work a trained model does to produce an answer. The customer sees a reply on her phone, but the model might be running thousands of kilometres away.

The computers doing that work, the storage holding records and the networks connecting them form the infrastructure. The platform is the software and services engineers use to run, update and monitor the application.

As IBM Technology’s Sam Anthony explains, sovereignty comes in degrees. The bank can choose a different balance of cost, speed and control for each task. It can retain control without owning every computer.
Setup	Example	Trade-off
On premises	The bank runs the model in its own data centre, a facility housing computers and storage.	The bank can schedule its own model updates. It also pays for equipment that may sit idle outside busy periods.
Public cloud	The bank rents computing resources from a provider that also serves other customers.	It can add capacity quickly. It must check who has permission to change settings and where requests may be processed.
Hybrid cloud	The bank connects its private systems to a public cloud. It handles account questions internally and uses the cloud for general queries about published fees.	It can choose a setup for each task. It must keep private details out of the public information service.


“Public” describes who can rent the service. The bank’s records can still be private.

Consider a customer who asks, “What’s this fee?” and attaches a bank statement. The question sounds general. The attachment is private. In this hybrid design, the app must keep the whole request inside the bank’s approved account service.
What changes when the assistant becomes an agent?
An AI agent is software that can choose steps and use tools to complete a task. A tool is a specific function the application makes available, such as looking up a transaction or opening a dispute.

Return to the two ₹2,400 charges. Two purchases can cost the same. A dispute asks the bank to investigate a charge. A refund returns money. The customer’s first question authorises neither action under our fictional bank’s rules.

Here’s how the bank could divide responsibility.
Action	Who decides?
Look up the two charges	The bank’s account service checks that the signed-in customer can view them.
Draft a dispute	The agent prepares a summary. The customer can correct it.
Submit the dispute	The bank’s software requires the customer to confirm the selected charge and summary. It returns a case number after accepting the dispute.
Refund ₹2,400	The agent has no access to the refund tool. An authorised reviewer handles that decision under the bank’s policy.


The critical detail is where the rule is enforced. The software that accepts disputes checks the confirmation itself. If the agent changes the charge or the summary, the customer must confirm again.
Can the bank explain what happened?
Suppose the customer selects the second charge, checks the summary and confirms. Later she asks, “You opened a case. Why haven’t I received a refund?”
- Explainability means giving an understandable reason grounded in the facts. The customer confirmed a dispute. The bank still needs to establish whether there was a duplicate payment.
- Auditability means a reviewer can reconstruct events. The records show which model and tools were used, which charge the customer confirmed and whether the bank accepted the case.
- Accountability means someone is responsible for the outcome. The disputes team owns the case. The team operating the assistant can suspend the tool if it submits incorrect requests.
The app should take the case number and status directly from the bank’s records. A model can invent a convincing case number.
How does the bank keep track as more teams adopt AI?
Suppose three teams rely on the retiring model. Customer support and translation use it directly. A third team relies on it through a supplier’s app. How will the bank find all three before the deadline?

Using AI tools without the organisation’s approval or oversight is called shadow AI. A slow approval process can encourage workarounds. One remedy is to make the approved option easy to use.

The bank can offer a catalogue of approved models and tools. Each entry lists permitted uses, where the service runs and who is responsible for it. A developer choosing “Translate public notices” gets a tested model with no connection to customer accounts.

The catalogue shows what’s allowed. A separate inventory records what each team actually uses, including model versions and services supplied by other companies. The bank can use that list to contact the teams affected by the retirement.

Governance means setting rules, assigning responsibility and checking that the rules work. Here’s how the bank could apply those rules throughout the AI lifecycle, from selecting data to retiring a model.
1. Before release, select the data the model needs and check where it comes from. Test it on fictional disputes in Tamil and English. Inspect the chosen charge, the reply and every action it attempts.
2. During use, check permissions on every tool request. Block attempts to use an unapproved service, even when the usual provider is unavailable.
3. When updating the model, repeat the tests before releasing the change. Monitor live results for errors such as invented case numbers. Pause the affected feature if it fails.
4. Before retiring the old service, verify that every affected team has switched or has a working alternative. Then withdraw access and check what data the provider still holds.
Could the bank handle the shutdown?
I’d try these three variations of the original complaint in a test version of the app.
What changes?	What should happen?
The customer asks in Tamil, “நான் ₹2,400-க்கு ஒரு ஜோடி காலணிகள் மட்டுமே வாங்கினேன். என் கணக்கில் ஏன் ₹2,400 இரண்டு முறை பதிவாகியுள்ளது?”	The assistant recognises the same concern, replies in Tamil and asks which charge the customer wants to investigate.
Before confirming, the customer says, “Wait, I recognise both payments.”	The agent stops. No dispute is submitted.
The model service goes offline before the customer can report the problem.	The app still lets the customer select a transaction and submit a dispute through a standard form.


The last test checks something a model score can’t tell us. Can the bank keep a critical service available when the model is gone? The ability to operate, change course and recover under the bank’s own direction is part of operational sovereignty.
My takeaway
I’d start with two questions.
If the model makes a mistake, can we stop it from taking the wrong action?

If the provider withdraws the model, can the customer still get the job done?

For this bank, the customer chooses which charge to dispute. Even with the assistant switched off, she can report it and get a case number.
