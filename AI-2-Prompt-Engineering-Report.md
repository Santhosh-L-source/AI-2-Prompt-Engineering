# AI-2: Prompt Engineering Experiments

## 1. Introduction

This report documents practical experiments with three prompt-engineering techniques: zero-shot versus few-shot prompting, direct prompting versus step-by-step mathematical prompting, and structured JSON output. The purpose was to compare how instructions and examples affect the consistency, accuracy, and format of model responses.

- **Model used:** ChatGPT (GPT-6)
- **Environment:** ChatGPT conversation interface
- **Temperature:** Not exposed or configurable in this interface; no temperature value is claimed.
- **API / JSON mode:** No API call or JSON-mode feature was used. The structured-output experiment used prompt instructions only.

The prompt and output records below are from the ChatGPT experiments documented in this report. They are not results from the OpenAI Playground or Google AI Studio, and the tests should not be interpreted as a statistical benchmark.

---

## 2. Zero-shot vs. Few-shot Prompting

### 2.1 Objective

Classify customer-support tickets into one category and one urgency level.

**Categories:** `BILLING`, `BUG`, `FEATURE_REQUEST`, `ACCOUNT`  
**Urgency levels:** `LOW`, `MEDIUM`, `HIGH`

For consistent evaluation, I used these rules:

- **HIGH:** The user is blocked from an important function, cannot access their account, or reports a potentially serious payment problem.
- **MEDIUM:** The problem needs support but does not clearly block account access or an important function.
- **LOW:** A general question or non-urgent feature suggestion.

### 2.2 Test tickets

1. `I was charged twice for my Pro subscription this month. Can you refund one charge?`
2. `When I try to export the data from the dashboard, I always get a 500 error.`
3. `It would be great if there was a dark mode for the mobile app.`
4. `I've forgotten my password and no reset link came through after 20 minutes.`
5. `Is it possible for me to change the payment method to an annual one and get an invoice?`

### 2.3 Zero-shot prompt

```text
Classify the following customer support ticket into exactly one category
(BILLING, BUG, FEATURE_REQUEST, ACCOUNT) and one urgency level
(LOW, MEDIUM, HIGH).

Return only this format:
CATEGORY | URGENCY

Ticket: "<ticket text>"
```

### 2.4 Zero-shot raw outputs

**Ticket 1**
```text
BILLING | MEDIUM
```

**Ticket 2**
```text
BUG | HIGH
```

**Ticket 3**
```text
FEATURE_REQUEST | LOW
```

**Ticket 4**
```text
ACCOUNT | HIGH
```

**Ticket 5**
```text
BILLING | LOW
```

### 2.5 Few-shot prompt (four examples)

```text
For each customer support ticket, assign exactly one category
(BILLING, BUG, FEATURE_REQUEST, ACCOUNT) and one urgency level
(LOW, MEDIUM, HIGH).

Return only:
CATEGORY | URGENCY

Examples:
Ticket: "I keep getting the error 'account not found' despite having
an account created months ago."
Output: BUG | HIGH

Ticket: "Is it possible to have multiple payment options in the
billing section?"
Output: FEATURE_REQUEST | LOW

Ticket: "I cannot log in because I forgot my password."
Output: ACCOUNT | MEDIUM

Ticket: "Unable to make payments for two consecutive days."
Output: BILLING | HIGH

Now classify this ticket:
"<ticket text>"
```

### 2.6 Few-shot raw outputs

**Ticket 1**
```text
BILLING | HIGH
```

**Ticket 2**
```text
BUG | HIGH
```

**Ticket 3**
```text
FEATURE_REQUEST | LOW
```

**Ticket 4**
```text
ACCOUNT | MEDIUM
```

**Ticket 5**
```text
BILLING | LOW
```

### 2.7 Evaluation and comparison

The expected labels below follow the urgency rules defined in Section 2.1.

| Ticket | Expected label | Zero-shot output | Few-shot output |
|---|---|---|---|
| 1 | BILLING \| HIGH | BILLING \| MEDIUM | BILLING \| HIGH |
| 2 | BUG \| HIGH | BUG \| HIGH | BUG \| HIGH |
| 3 | FEATURE_REQUEST \| LOW | FEATURE_REQUEST \| LOW | FEATURE_REQUEST \| LOW |
| 4 | ACCOUNT \| HIGH | ACCOUNT \| HIGH | ACCOUNT \| MEDIUM |
| 5 | BILLING \| LOW | BILLING \| LOW | BILLING \| LOW |

| Measure | Zero-shot | Few-shot |
|---|---:|---:|
| Correct categories | 5/5 (100%) | 5/5 (100%) |
| Correct urgency labels | 4/5 (80%) | 4/5 (80%) |
| Exact category-and-urgency matches | 4/5 (80%) | 4/5 (80%) |
| Required output format followed | 5/5 | 5/5 |
| Extra explanation added | No | No |

**Analysis:** Both approaches classified all five ticket categories correctly and followed the requested output format. Few-shot prompting did not improve the overall exact-match score in this small test: it corrected the urgency for the duplicate-charge ticket but rated the password-reset problem as medium, apparently influenced by the medium-urgency password example. This shows that examples can guide a model's output, but examples that are not sufficiently similar to the test case can also introduce inconsistent decisions.

---

## 3. Direct Prompting vs. Step-by-Step Mathematical Prompting

### 3.1 Problem statement

A store sells notebooks for $4 each and pens for $1.50 each. On Monday, Maya buys 3 notebooks and some pens, spending $19.50 in total. On Tuesday, she returns 1 notebook and receives a full refund. She also buys twice as many pens as she bought on Monday. How much net money did Maya spend across Monday and Tuesday combined?

### 3.2 Direct prompt

```text
Answer the following problem with ONLY the final dollar amount.
Do not show any calculations.

A store sells notebooks for $4 each and pens for $1.50 each.
On Monday, Maya buys 3 notebooks and some pens, spending $19.50
in total. On Tuesday, she returns 1 notebook and receives a full
refund. She also buys twice as many pens as she bought on Monday.
How much net money did Maya spend across Monday and Tuesday combined?
```

**Raw output**

```text
$30.50
```

### 3.3 Step-by-step prompt

```text
Solve the following mathematical problem.

Break the calculation into clear steps. Identify the number of pens
purchased on Monday, calculate Tuesday's expenses and refund, and
determine the total net expenditure.

A store sells notebooks for $4 each and pens for $1.50 each.
On Monday, Maya buys 3 notebooks and some pens, spending $19.50
in total. On Tuesday, she returns 1 notebook and receives a full
refund. She also buys twice as many pens as she bought on Monday.
How much net money did Maya spend across Monday and Tuesday combined?
```

**Raw output**

```text
1. Monday's notebook cost: 3 × $4 = $12.
2. Monday's pen spending: $19.50 − $12 = $7.50.
3. Number of pens bought Monday: $7.50 ÷ $1.50 = 5 pens.
4. Tuesday's pen purchase: 2 × 5 = 10 pens, costing 10 × $1.50 = $15.
5. Tuesday's notebook refund: −$4.
6. Tuesday's net spending: $15 − $4 = $11.
7. Total net spending: $19.50 + $11 = $30.50.

Final answer: $30.50
```

### 3.4 Evaluation

| Measure | Direct prompt | Step-by-step prompt |
|---|---|---|
| Correct final answer | Yes | Yes |
| Final amount | $30.50 | $30.50 |
| Intermediate calculations shown | No, as requested | Yes |
| Calculations can be checked from the output | No | Yes |

**Analysis:** Both prompts produced the correct final answer, so this experiment did not show an improvement in final-answer accuracy. The step-by-step instruction made the intermediate values visible and easier to verify. In this example, the main benefit was explainability and checking the arithmetic, not a more accurate result.

---

## 4. Structured JSON Output

### 4.1 Objective and target schema

The objective was to extract the person or vendor name, date, amount, and currency from short transaction descriptions.

The required schema was:

```json
{
  "name": "string or null",
  "date": "YYYY-MM-DD or null",
  "amount": 0.0,
  "currency": "USD, EUR, or INR"
}
```

A result is counted as fully successful only when it is valid JSON, has all four exact fields, uses the required types and date format, and extracts the correct values. The amount must be a JSON number, not a string. A missing date must be JSON `null`.

### 4.2 Test inputs

To avoid a changing interpretation of the word “yesterday,” the first input uses the explicit date only.

1. `Priya repaid me 45 dollars on Nov 24th, 2026, for the pizza.`
2. `Acme Cloud Services Invoice #8821. Amount Due: $1,299.50 by 2026-12-01. Kindly pay.`
3. `Purchased coffee at Blue Bottle worth ₹350 on 15/11/2026. Didn't enter this expense before.`
4. `19.99 EUR refund to Alex Mercer. Date not available on receipt.`
5. `Spotify Family subscription. Bill: $16.99 on November 3rd 2026.`

### 4.3 Attempt 1: Simple prompt without an explicit schema

**Prompt**

```text
Extract the person or vendor name, date, and amount from the text below
and return the result as JSON:

"<input text>"
```

**Raw output — Input 1**

```json
{
  "name": "Priya",
  "date": "Nov 24th, 2026",
  "amount": "$45"
}
```

**Raw output — Input 2**

```json
{
  "vendor": "Acme Cloud Services",
  "invoice_number": "8821",
  "due_date": "2026-12-01",
  "amount_due": "$1,299.50"
}
```

**Raw output — Input 3**

```json
{
  "merchant": "Blue Bottle",
  "date": "15/11/2026",
  "amount": "₹350"
}
```

**Raw output — Input 4**

~~~text
Here is the extracted information:
```json
{"name":"Alex Mercer","date":null,"amount":"19.99 EUR"}
```
~~~

**Raw output — Input 5**

```json
{
  "name": "Spotify Family",
  "date": "November 3rd, 2026",
  "amount": 16.99
}
```

### 4.4 Attempt 1 validation

| Input | Syntactically valid JSON as returned? | Exact fields and types? | Fully correct against schema? | Reason |
|---|---|---|---|---|
| 1 | Yes | No | No | Amount is a string with a currency symbol; currency field is missing; date is not normalized. |
| 2 | Yes | No | No | Field names differ from the schema; amount is a formatted string; currency field is missing. |
| 3 | Yes | No | No | Uses `merchant` instead of `name`; date is not normalized; amount is a string; currency field is missing. |
| 4 | No | No | No | The response includes prose and Markdown fences; amount is a string; currency is not a separate field. |
| 5 | Yes | No | No | Currency field is missing and date is not normalized. |

- **Syntactically valid JSON outputs:** 4/5 (80%)
- **Fully correct outputs matching the required schema:** 0/5 (0%)

### 4.5 Attempt 2: Explicit schema, rules, and example

**Prompt**

```text
You are a transaction information extraction assistant.

Extract transaction information and return ONLY raw, valid JSON.
Do not include Markdown code fences or additional explanation.

Follow this exact schema:
{
  "name": "string or null",
  "date": "YYYY-MM-DD or null",
  "amount": 0.0,
  "currency": "USD, EUR, or INR"
}

Rules:
1. Name must contain the person or vendor name.
2. Convert dates into YYYY-MM-DD format.
3. If the date is missing, return null.
4. Amount must be a JSON number, not a string.
5. Do not include currency symbols or commas in the amount.
6. Currency must be USD, EUR, or INR.
7. Include all four keys in every response.
8. Return only the JSON object.

Example:
Input: "Paid ₹500 to Zomato on 02/10/2026 for lunch."
Output: {"name":"Zomato","date":"2026-10-02","amount":500,"currency":"INR"}

Input: "<input text>"
```

**Raw output — Input 1**

```json
{"name":"Priya","date":"2026-11-24","amount":45,"currency":"USD"}
```

**Raw output — Input 2**

```json
{"name":"Acme Cloud Services","date":"2026-12-01","amount":1299.50,"currency":"USD"}
```

**Raw output — Input 3**

```json
{"name":"Blue Bottle","date":"2026-11-15","amount":350,"currency":"INR"}
```

**Raw output — Input 4**

```json
{"name":"Alex Mercer","date":null,"amount":19.99,"currency":"EUR"}
```

**Raw output — Input 5**

```json
{"name":"Spotify","date":"2026-11-03","amount":16.99,"currency":"USD"}
```

### 4.6 Attempt 2 validation

| Input | Valid JSON? | Exact fields and types? | Correct extracted values? | Fully successful? |
|---|---|---|---|---|
| 1 | Yes | Yes | Yes | Yes |
| 2 | Yes | Yes | Yes | Yes |
| 3 | Yes | Yes | Yes | Yes |
| 4 | Yes | Yes | Yes | Yes |
| 5 | Yes | Yes | Yes | Yes |

- **Syntactically valid JSON outputs:** 5/5 (100%)
- **Fully correct outputs matching the required schema:** 5/5 (100%)

**Analysis:** The simple prompt produced JSON-like responses in most cases, but the field names, date formats, amount types, and currency information were inconsistent. The explicit schema and rules gave the model a precise target and improved the five results to the required format. The example also demonstrated the exact key names and date normalization. JSON mode or a structured-output API feature was not tested, so no claim is made about those features.

---

## 5. Final Takeaways

- **Zero-shot vs. few-shot:** Both methods achieved the same exact-match score in this five-ticket test. Examples influenced the urgency assigned to some tickets, but did not improve the overall score; example quality and similarity matter.
- **Direct vs. step-by-step prompting:** Both methods gave the correct final result. Asking for calculation steps made the answer easier to audit but did not improve final-answer accuracy in this example.
- **Structured output:** An explicit schema, fixed field names, type rules, date normalization rules, and a format example made JSON responses more consistent in the test set.

## 6. Conclusion

These experiments show that prompt design affects the structure and consistency of model responses. Few-shot examples can guide classification but may also transfer an unsuitable pattern. Step-by-step instructions can make calculations easier to inspect, while explicit schemas and formatting rules are useful for structured extraction. The results are limited to the small test sets and the ChatGPT interface used here; more test cases and repeated runs would be needed to make broader reliability claims.

---

## Submission note

This is a report of ChatGPT-generated responses documented in this session. It is not evidence of a separate run in OpenAI Playground, Google AI Studio, or an API. Before submitting, make sure your internship rules accept ChatGPT as the experiment environment and that the listed prompts and outputs match the records you are comfortable standing behind.
