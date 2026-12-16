# Predictive vs Generative AI: How They Work and When to Use Each

*AI Digest · AI fundamentals*

It’s 7 pm in Chennai. You order dinner, and the app promises delivery by 7:30 pm. A few minutes later, you receive a message.

> Sorry for the delay. Your order is now expected around 7:42 pm.

That short update could involve three different AI tasks.

| Question the app needs to answer | Example output | Task |
|---|---|---|
| Will the order miss the promised time? | Likely to be late | Classification |
| How long will delivery take from the time of the order? | 42 minutes | Regression |
| How should we explain the delay to the customer? | A short apology with the revised arrival time | Generation |

**Predictive AI** estimates an unknown outcome. **Generative AI** creates content in response to an instruction or other input.

Prediction also covers the present. A spam filter estimates whether a message already in your inbox is spam. It doesn’t have to predict a future event.

## How a predictive model learns from past orders

Suppose the delivery company has records of past orders. Each record includes the distance, the restaurant’s workload, the traffic conditions and the actual delivery time.

The information available when making the prediction is called the **input**. Individual details, such as distance and traffic, are called **features**. The answer the model learns to predict is the **target**.

Here are three illustrative training examples. Each customer was promised delivery within 30 minutes.

| Distance | Orders waiting at the restaurant | Traffic | Actual delivery time | Was it late? |
|---|---:|---|---:|---|
| 2 km | 3 | Light | 18 minutes | No |
| 4 km | 8 | Moderate | 30 minutes | No |
| 6 km | 15 | Heavy | 46 minutes | Yes |

Use the first three columns as inputs. The company can now teach two different tasks by changing the target.

- **Was it late?** Use the last column to teach classification.
- **How many minutes did it take?** Use the fourth column to teach regression.

This is **supervised learning**. During *training*, the model learns patterns from examples with known answers. During *inference*, it uses those patterns to estimate an answer for a new order. The actual delivery time becomes available only afterwards.

## Classification — Which category fits?

Imagine a receptionist sorting customer requests into labelled trays. Each tray represents a category. The task is to decide where each request belongs.

A classification model makes a similar choice. Its possible answers are **discrete**, meaning they are distinct options. A spam filter might have only two labels, *spam* and *legitimate*. The model can be uncertain even when it has to choose just one.

| Type | How it works | Example |
|---|---|---|
| **Binary** | Choose between two categories. | Is this order late or on time? |
| **Multiclass** | Choose one of several categories. | Which team should handle this ticket — billing, delivery or technical support? |
| **Multilabel** | Assign every category that applies. | “My food arrived cold and an item was missing” gets both *quality issue* and *missing item*. |

### Why is 87% still classification?

Suppose the model predicts an **87% chance of a late delivery**. The number describes uncertainty about a category. The eventual outcome is still either late or on time.

The app might send a warning when the estimated chance is at least 80%. That cut-off is called a **threshold**. With an 80% threshold, this order triggers a warning. With a 90% threshold, it doesn’t. The model’s estimate stayed the same. The business changed its decision rule.

The 42-minute estimate answers a different question. It doesn’t tell us the probability of a delay on its own.

How would we check whether 87% is a trustworthy estimate? Look at many orders that received a prediction close to 87%. If roughly 87 out of every 100 such orders arrive late, the model is **well calibrated** around that score. One on-time delivery alone cannot settle the question.

### When 90% accuracy is a poor result

Imagine 100 orders. Of these, 90 arrive on time and 10 are late. A model that always predicts “on time” achieves 90% accuracy and misses every delay.

Now try a second model. It flags 12 orders, and 8 of them actually arrive late.

| Measure | Question | Result |
|---|---|---|
| **Precision** | Of the 12 orders flagged, how many were late? | 8 out of 12, or about 67% |
| **Recall** | Of the 10 late orders, how many did we catch? | 8 out of 10, or 80% |

That means four customers received unnecessary warnings and two delays went undetected. The team can now discuss which mistake matters more.

## Regression — How much or how long?

Suppose the customer asks at checkout, “How long will delivery take?” The label *late* offers very little help. A delay of two minutes and a delay of forty minutes belong to the same category.

**Regression** estimates a numerical quantity. Delivery time is **continuous** because it can take values between whole numbers, such as 41.5 minutes. The app may round the estimate for display.

For an order that takes 45 minutes, an estimate of 42 minutes is far more useful than an estimate of 25 minutes. The size of the error matters.

One simple way to evaluate regression is **mean absolute error (MAE)**. Take the size of each error, ignore whether the estimate was too high or too low, and calculate the average.

| Order | Estimated time | Actual time | Absolute error |
|---|---:|---:|---:|
| A | 42 min | 45 min | 3 min |
| B | 30 min | 28 min | 2 min |
| C | 35 min | 42 min | 7 min |

The **MAE is (3 + 2 + 7) ÷ 3 = 4 minutes**. That’s an average, so an individual estimate can miss by more. Order C was off by 7 minutes.

### The same problem can be framed either way

| Industry | Classification | Regression |
|---|---|---|
| Housing | Is the monthly rent below ₹25,000? | What is the expected monthly rent? |
| Manufacturing | Will the machine fail in the next week? | How many operating hours remain before failure? |
| Retail | Will this product sell out tomorrow? | How many units will customers buy tomorrow? |

**A number can be a label.** If 1 means billing and 2 means delivery, subtracting them tells us nothing useful. By contrast, selling 12 units instead of 10 means two extra sales. Counts are discrete, yet estimating a count can still be a regression task.

### Where does time-series forecasting fit?

A **time series** is a sequence of observations recorded over time, such as the number of dinner orders received each hour.

A restaurant may see a gradual rise in orders over several months, called a **trend**, and a repeated Friday evening rush, called **seasonality**. Forecasting uses patterns over time to estimate future values.

A forecast of 240 orders next Friday is both a numerical prediction and a time-series forecast. The two descriptions can overlap.

## How generative AI works

During training, a generative model learns patterns from examples of text, images or other content. When you give it a **prompt** (an instruction, a question or some context), it uses those patterns to produce a response.

Give a writing assistant the latest arrival estimate, the promised time and an instruction to apologise briefly. It could produce either of these messages.

> Your order should arrive around 7:42 pm. Sorry for the delay.

> We’re sorry for the wait. We expect your order around 7:42 pm, about 12 minutes later than promised.

The wording can vary. The facts still matter. If the assistant blames heavy rain without evidence or promises an unauthorised refund, the message fails even if it sounds convincing.

### If a language model predicts the next token, why is it generative?

A **token** is a piece of text. It might be a word, part of a word or a punctuation mark. A large language model (LLM) can generate a message by repeatedly predicting which token could come next.

After the phrase *Your order is expected to*, possible continuations include *arrive* and *reach*. The model assigns probabilities to possible next tokens. The system selects one, adds it to the text and repeats the process.

Many LLMs use a **Transformer**, a model design that uses **attention** to weigh relationships between tokens. In our example, the model needs to connect “promised” with 7:30 and “revised” with 7:42. Mixing up those relationships would change the message.

**Predicting the next token is how the model works. Writing the message is what we asked it to do.** The same LLM could also classify a complaint if the application asks it to choose a category.

Images can be generated differently. Many **diffusion models** learn how to remove noise from examples during training. To create an image, they start with random noise, like static on a TV, and gradually refine it into a picture guided by a prompt.

## Deterministic and probabilistic in plain English

Imagine a weather app. It shows a 70% chance of rain and recommends carrying an umbrella whenever the chance is at least 60%.

- A **probabilistic** forecast tells us how likely different outcomes are. Rain is more likely, but dry weather is still possible.
- **Deterministic** means the same inputs under the same conditions produce the same result. Apply the umbrella rule to 70% a hundred times and it recommends an umbrella every time.

Even the calculation that produces the 70% forecast can be deterministic. A repeatable calculation can describe an uncertain event.

Text generation adds another choice. A system can follow a fixed rule and select the most likely next token each time, or it can **sample**, giving several possible tokens a chance of being selected.

When the system samples, **temperature** controls how much it favours the leading options. A lower setting makes the most likely tokens even more likely. A higher setting gives less likely tokens a better chance. Lowering temperature can make wording more predictable, but it cannot verify a delivery time.

Here’s the important distinction. The delivery model estimates the chance of an **event in the world**. The language model estimates the chance of a **piece of text coming next**. A high probability for the word *arrive* tells us little about whether the rider is on time.

## Can both approaches use the same data?

Yes. **Structured data** has defined fields, like the rows and columns of an order table. **Unstructured data** includes free-form complaints, photographs and voice recordings.

| Same input | Predictive use | Generative use |
|---|---|---|
| Order details in a table | Estimate the arrival time. | Write a delivery update. |
| Customer complaint | Assign a support category. | Draft a response. |
| Photograph of a product | Classify the product as damaged or intact. | Write a description of the visible damage. |

The task determines how to check the result. Compare an estimate with the actual delivery time. Check a generated reply against the order record. Run tests on generated code.

## When to use both together

A subscription company wants to reduce **churn**, the loss of customers who cancel or stop renewing.

1. A predictive model estimates how likely a customer is to cancel in the next 30 days.
2. The application checks whether the customer can be contacted and which offers they qualify for.
3. A generative model drafts a message using the approved details.
4. The team checks the message for accuracy. To measure the effect of outreach, it can randomly divide eligible customers into two groups, send the message to one group and compare renewal rates.

A high churn score doesn’t tell us why someone might leave or whether a discount will persuade them to stay.

The two approaches can also work in reverse. Generative AI can create **synthetic data**, such as fictional examples of rare customer complaints, to help train a classifier. The team should check for privacy risks and unrealistic patterns, then test the classifier on separate real examples.

## My takeaway

I choose the approach by asking what the user needs.

- **Which category?** Classification.
- **How much or how long?** Regression.
- **What might demand look like over time?** Forecasting.
- **What should the message, image or code look like?** Generation.

For the dinner order, there’s an even simpler option. If every customer needs the same apology with a different arrival time, a fixed message template can do the job. Generative AI becomes more useful when the reply needs to address the customer’s particular question, language or situation.
