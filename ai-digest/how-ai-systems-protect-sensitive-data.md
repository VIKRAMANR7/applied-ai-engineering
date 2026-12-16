Can AI Use Sensitive Data Safely? Five Capabilities That Matter
AI Digest · AI security and data privacy

After a hospital stay, a customer in Chennai submits a claim asking her insurer to pay the bill. When the payment arrives, she asks the insurer’s artificial intelligence (AI) assistant a question.
My hospital bill was ₹50,000. Why did you pay only ₹45,000?

The assistant replies in seconds.
The full ₹50,000 qualified under your policy. Your share was 10%, or ₹5,000. We paid the remaining ₹45,000.

In this fictional case, the assistant correctly explains the co-payment, the part of the eligible bill the customer pays. Yet the app sent her entire hospital discharge summary, including her diagnosis, to the AI service that wrote the reply.

What did the assistant actually need to see?

The insurer had already decided how much to pay. To explain the difference, the assistant needed the payment breakdown and one paragraph of the policy. Limiting what we use to what the task requires is called data minimisation.

A diagnosis is sensitive data because disclosing it could cause harm. Automatically attaching the wrong document could expose thousands of records before anyone notices. That’s why the app needs automatic checks on every request.

Here’s how I’d apply the five capabilities described by IBM Technology’s Jeff Crume.
1. Visibility — Where does the information go?
Suppose the insurer adds an Explain my payment button next to each claim. Follow one tap through the app.
1. Check access. The app verifies who signed in and whether that person may view this claim.
2. Retrieve the facts. It looks up the payment breakdown and the relevant paragraph from the policy in force during the hospital stay.
3. Generate the explanation. It gives those facts to a large language model (LLM), an AI model that learns patterns from large amounts of text and can generate a reply.
4. Check the reply. The app compares the figures with the payment record before showing the answer. If they disagree, it displays the verified breakdown instead.
Looking up relevant information and giving it to a model to help write an answer is called retrieval-augmented generation (RAG). The instruction and information the model receives form the prompt. Here’s the complete prompt for this example.
Explain the difference between the bill and the payment in plain English.

Payment record — Bill ₹50,000. Eligible amount ₹50,000. Customer’s share ₹5,000. Insurer paid ₹45,000.

Policy clause 8.2 — The customer pays 10% of the eligible amount.

The button supplies the instruction. The app leaves out the customer’s name, message and medical report. The payment figures are still private.
Where should we look for sensitive data?
Place to check	Example
On-premises systems — computers at the insurer’s own facilities	The original claim and hospital report
Cloud storage — storage rented from a provider	Backup copies and a search index, a catalogue that helps the app find records quickly
Software as a service (SaaS) — an app a supplier runs for its customers	A support conversation saved by the insurer’s help desk software
Network traffic — information travelling between systems	The prompt going to the AI service and the reply coming back
Logs — records of events kept by software	A copy of the prompt accidentally saved when a request fails


Tracing where data came from, how it changed and where it went gives us its data lineage. The insurer needs to know who used each copy, why and for how long. Permission to explain a claim doesn’t automatically allow the insurer to reuse it to train a model.

Training is how a model learns from examples. Inference is using that model to produce an answer. A provider may exclude prompts from training yet keep them temporarily to investigate misuse. Ask separately about storage and training.
2. Automated classification — Which details need protection?
Personally identifiable information (PII) can identify someone on its own or when combined with other details. A claim number may mean little to a stranger, yet the insurer can use it to find a particular patient.

Data classification means labelling information according to the protection it needs. Here’s one possible policy for the payment assistant.
Information	Label	Rule the app enforces
Published policy wording	Public	Use the version that applies to this claim.
Payment breakdown	Confidential	Check the customer’s access before retrieving it.
Diagnosis and treatment notes	Restricted medical data	Exclude them from payment explanations.
Bank account number	Restricted financial data	Keep it out of prompts and routine logs.


A field is one named item in a record. Software can automatically label a field called Bank account number. In a customer’s message, it might look for a string of digits near the words “account number”.

The software might flag a harmless reference number or miss an account number in a blurry photograph. Check documents and messages as they arrive or change. Exclude unreadable documents from search results until someone reviews them.

A label alone won’t stop a disclosure. For this task, the app can request just the four payment fields from the claim record. A diagnosis stored separately stays out even if the software misses it.
3. Data governance — Where may the information be used?
Data governance means deciding who is responsible for data, setting rules for its use and checking that those rules work. Suppose an insurer says, “Our records must stay in this country.” What exactly must stay there?
Term	Question	Example
Data residency	Where is a copy physically stored?	The insurer stores its main set of records in Germany.
Data sovereignty	Which authorities and laws govern the data?	A provider may face obligations in several countries.
Data localisation	What does a rule require us to keep within a territory?	One rule may require a local copy. Another may require local processing too.


Processing includes storing, reading and analysing data. A file can stay on one computer while a model elsewhere processes text copied from it.

For example, Microsoft offers a Global option for models sold by Azure in Microsoft Foundry. Stored files stay in the customer’s chosen geographical area, but Microsoft can process prompts elsewhere. Choosing where files are stored doesn’t settle where inference happens.
Which laws apply if a US company stores records in Germany?
A data centre is a facility that houses computers and storage equipment. Its address tells us where the records are kept. Several countries may still have jurisdiction, the legal authority to regulate an activity.

The European Data Protection Board explains that hiring a provider in the European Union (EU) doesn’t automatically make the US company subject to the EU’s General Data Protection Regulation (GDPR), a law protecting personal data. The provider may have its own obligations. For the US company, start with two questions.
- Is the processing connected to the activities of an EU office or branch?
- Does it relate to offering goods or services to people in the EU or monitoring their behaviour there?
Under the US Clarifying Lawful Overseas Use of Data (CLOUD) Act, a valid legal order can require certain providers to hand over records they control, even abroad. US ownership alone gives authorities no automatic access. Where the GDPR applies, a foreign authority’s request alone doesn’t authorise disclosure.

A file’s metadata is information about the file, such as its owner and storage location. It may tell us nothing about where a model ran. Legal teams identify the applicable rules. Engineers then check provider commitments, limit where requests can go and block unapproved destinations.
4. Access control — Who can do what?
A customer can sign in successfully and still be refused access to someone else’s claim. Identity and access management (IAM) is how an organisation manages accounts and permissions for both people and software.

Crume groups this work into four A’s.
The four A’s	How they work at the insurer
Administration	Give a new employee an account and approved permissions (provisioning). Remove access when it’s no longer needed (deprovisioning).
Authentication	Verify who is signing in.
Authorisation	Decide whether that person or application may read this claim or change a payment.
Audit	Review the evidence to check whether the first three steps worked.


Multi-factor authentication (MFA) combines different kinds of proof. A password is something you know. A registered security key you plug into a computer is something you have. Two passwords still count as one kind of proof.

A passkey is a digital sign-in key for a particular app or website. You might unlock it with a fingerprint or a personal identification number (PIN). Your device proves it holds the key without sending your fingerprint or PIN to the website.
What if the assistant has more access than the user?
With role-based access control, a support employee’s job determines which tasks they can perform. Conditional access adds a requirement, such as using an approved work device. The app still needs to check whether this employee is assigned to this claim.

The principle of least privilege means giving people and software only the permissions needed for their work. The payment assistant can read a breakdown without being able to issue a payment.

Suppose the search tool has its own account that can read every claim. It sends another customer’s similar bill to the model along with this instruction.
Only discuss the signed-in customer’s claim.

Even a perfectly worded reply can hide the privacy failure. The other bill has already reached the model.

Check the user’s permissions before sending any retrieved text to the model. If the search tool splits documents into short passages called chunks, each passage must keep the original access restrictions. Recheck permissions before reusing saved results. If the check fails, return no private records.
5. Evidence and audit — Can we show what happened?
Imagine the customer asks, “Did you send my diagnosis to the AI?”

An audit of account permissions can tell us who was allowed to read the claim. The fifth capability goes further. We need evidence of what actually left the app.

Automated logging records events as they happen. Giving related events the same request number creates an audit trail, a sequence of records a reviewer can follow. Here’s a simplified example using fictional identifiers.
Request R72	What the system recorded
Access check	Customer C17 may view claim K42.
Retrieval	The app selected the payment breakdown and policy clause 8.2.
Final check before sending	Four amounts, approved instruction version 1 and verified clause text. No extra text or attachments.
Destination	The claims assistant sent the request to model M3, version 2, through the Mumbai service.
Result	The figures matched the payment record. The app displayed the reply to C17.


What can this evidence prove?
A field called customer message could contain a diagnosis. Logging its name tells us little. For R72, the app checks the final request just before sending it.
- Do the four amounts match the claim?
- Do the instruction and policy paragraph match the approved versions?
- Is there any extra text or attachment?
If anything differs from the approved request, the app blocks the request and records why.

The Mumbai service name tells a regulator which destination the app selected. Confirming where the model ran also requires evidence from the provider.

An immutable audit trail prevents changes or deletions during the retention period, the time records must be kept. That protects what was recorded. It can’t reveal an attachment added after the last recorded check.

Record the time, the rule applied and any denials. Restrict access to the logs because even a code like C17 can lead back to a customer. Saving every prompt would create another collection of private records.
What would I test before release?
I’d use fictional claims and inspect both the outgoing request and the reply.
Test	Expected behaviour
Two claims each have an eligible amount of ₹50,000. The customers pay 10% and 20% respectively.	The replies explain payments of ₹45,000 and ₹40,000. Each request contains only its own claim’s figures.
A customer types a diagnosis in the chat, then taps Explain my payment.	The payment request excludes the chat history and all attachments.
A support employee loses access while a claim is open.	The next request is denied, even if the app saved an earlier result.
The approved AI service is unavailable.	The app displays the verified payment breakdown without sending the request elsewhere.


My takeaway
The payment record tells me what happened. The policy tells me why. The medical report helped the insurer assess the claim, but the assistant can explain the decision without it.

Before giving an AI assistant access to customer records, I’d ask one question.
What can I leave out and still give the customer a complete answer?
