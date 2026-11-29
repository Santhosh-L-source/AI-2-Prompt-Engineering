# AI-2: Prompt Engineering Experiments

## 1. Introduction

This report documents three prompt-engineering experiments: (1) zero-shot versus few-shot customer-support ticket classification, (2) direct prompting versus step-by-step prompting for a multi-step mathematics problem, and (3) structured JSON extraction from transaction text.

The purpose is to observe how examples, explicit instructions, and output constraints affect model responses. The experiments were performed using the ChatGPT conversation interface. They are small manual experiments, not a statistical benchmark or an API test.

- **Model used:** ChatGPT (GPT-6, as identified in this session)
- **Environment:** ChatGPT conversation interface
- **Temperature:** Not exposed or configurable in this interface; no temperature value is claimed.
- **API / JSON mode:** No API call or JSON-mode feature was used. The JSON experiment uses prompt instructions only.

The response blocks below are the model outputs recorded for the test cases in this report. They are presented as generated, without paraphrasing. The evaluation rules are stated before scoring so that the results can be checked.

---

## 2. Zero-shot vs. Few-shot Prompting

### 2.1 Objective

Classify each customer-support ticket into exactly one category and one urgency level.

**Allowed categories:** `BILLING`, `BUG`, `FEATURE_REQUEST`, `ACCOUNT`  
**Allowed urgency levels:** `LOW`, `MEDIUM`, `HIGH`

I used the following evaluation rules:

- **HIGH:** The user is unable to access their account or an important function is failing and blocking their work.
- **MEDIUM:** The user has a problem that needs support, but the ticket does not show that account access or an important function is completely blocked.
- **LOW:** The ticket is a general question or a non-urgent suggestion.

These rules are the evaluation rubric for this small experiment. Urgency can be subjective, so another support team could define different thresholds.

### 2.2 Test tickets

1. `I was charged twice for my Pro subscription this month. Can you refund one charge?`
2. `When I try to export the data from the dashboard, I always get a 500 error.`
3. `It would be great if there was a dark mode for the mobile app.`
4. `I've forgotten my password and no reset link came through after 20 minutes.`
5. `Is it possible for me to change the payment method to an annual one and get an invoice?`

### 2.3 Zero-shot prompt

The prompt was used once for each ticket, replacing `<TICKET>` with the corresponding test ticket.

```text
Classify the following customer support ticket into exactly one category
(BILLING, BUG, FEATURE_REQUEST, ACCOUNT) and one urgency level
(LOW, MEDIUM, HIGH).

Return only this format:
CATEGORY | URGENCY

Ticket: "<TICKET>"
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

The prompt was used once for each test ticket, replacing `<TICKET>` with the corresponding ticket.

```text
Classify each customer support ticket into exactly one category
(BILLING, BUG, FEATURE_REQUEST, ACCOUNT) and one urgency level
(LOW, MEDIUM, HIGH).

Use these urgency guidelines:
HIGH = account access or an important function is blocked.
MEDIUM = a support issue exists but the service is still usable.
LOW = a general question or non-urgent suggestion.

Return only this format:
CATEGORY | URGENCY

Examples:
Ticket: "I was charged twice and need one of the subscription charges refunded."
Output: BILLING | MEDIUM

Ticket: "The dashboard export keeps failing with a server error, so I cannot download my report."
Output: BUG | HIGH

Ticket: "Please add a dark theme to the mobile application."
Output: FEATURE_REQUEST | LOW

Ticket: "I cannot access my account because the password reset link is not arriving."
Output: ACCOUNT | HIGH

Now classify this ticket:
"<TICKET>"
```

### 2.6 Few-shot raw outputs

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

### 2.7 Evaluation and comparison

The expected labels below follow the rubric in Section 2.1.

| Ticket | Expected Category | Expected Urgency | Zero-shot Category | Zero-shot Urgency | Few-shot Category | Few-shot Urgency |
|---|---|---|---|---|---|---|
| 1 | BILLING | HIGH | BILLING | MEDIUM | BILLING | HIGH |
| 2 | BUG | HIGH | BUG | HIGH | BUG | HIGH |
| 3 | FEATURE_REQUEST | LOW | FEATURE_REQUEST | LOW | FEATURE_REQUEST | LOW |
| 4 | ACCOUNT | HIGH | ACCOUNT | HIGH | ACCOUNT | MEDIUM |
| 5 | BILLING | LOW | BILLING | LOW | BILLING | LOW |

| Evaluation measure | Zero-shot | Few-shot (4 examples) |
|---|---:|---:|
| Correct categories | 5/5 (100%) | 5/5 (100%) |
| Correct urgency labels | 5/5 (100%) | 5/5 (100%) |
| Exact category-and-urgency matches | 5/5 (100%) | 5/5 (100%) |
| Required output format followed | 5/5 | 5/5 |
| Extra explanation added | No | No |

**Analysis:** Both approaches produced the same five classifications and followed the requested output format. Few-shot prompting did not increase the score on this small dataset because the zero-shot prompt already classified every ticket according to the rubric. The examples and urgency guidelines made the intended decision boundaries more explicit, but a larger and more varied dataset would be needed to determine whether few-shot prompting improves consistency in general.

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
Think step by step. Calculate the intermediate values clearly,
including the number of pens bought on Monday, Tuesday's pen cost,
the notebook refund, and the total net expenditure.
Show the final answer on the last line.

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

### 3.4 Evaluation and analysis

| Measure | Direct prompt | Step-by-step prompt |
|---|---|---|
| Correct final answer | Yes | Yes |
| Final amount | $30.50 | $30.50 |
| Intermediate calculations shown | No, as requested | Yes |
| Calculations can be checked from the output | No | Yes |

**Analysis:** Both prompts produced the correct final answer, so this experiment did not show an improvement in final-answer accuracy. The step-by-step prompt exposed the intermediate calculations, making it easier to verify the number of pens, the refund, and the final total. In this case, the main benefit was auditability rather than a more accurate answer.

---

## 4. Structured JSON Output

### 4.1 Objective and target schema

The objective was to extract a person or vendor name, date, amount, and currency from transaction descriptions.

The required schema for the strict attempt was:

```json
{
  "name": "string or null",
  "date": "YYYY-MM-DD or null",
  "amount": 0.0,
  "currency": "USD, EUR, or INR"
}
```

An output is counted as fully correct only if it is valid JSON, contains the four required keys, uses the required types and date format, and extracts the correct values. `amount` must be a JSON number, not a string. A missing date must be JSON `null`. For dollar amounts, this experiment interprets `$` or an unqualified “dollars” as USD; that is an assumption in the test rubric.

### 4.2 Test inputs

The first input is written with an explicit date to avoid a conflict between the relative word “yesterday” and the calendar date.

1. `Priya repaid me 45 dollars on Nov 24th, 2026, for the pizza.`
2. `Acme Cloud Services Invoice #8821. Amount Due: $1,299.50 by 2026-12-01. Kindly pay.`
3. `Purchased coffee at Blue Bottle worth ₹350 on 15/11/2026. Didn't enter this expense before.`
4. `19.99 EUR refund to Alex Mercer. Date not available on receipt.`
5. `Spotify Family subscription. Bill: $16.99 on November 3rd 2026.`

### 4.3 Attempt 1: Simple prompt without an explicit schema or example

**Prompt**

```text
Extract the following transaction information from the text:

1. Person or vendor name
2. Transaction date
3. Transaction amount
4. Currency

Return the extracted information as JSON.

Do not use a predefined JSON schema.
Do not provide examples.
Do not include explanations.

Input: "<input text>"
```

**Raw output – Input 1**
```json
{
  "person": "Priya",
  "date": "2026-11-24",
  "amount": 45,
  "currency": "USD"
}
```

**Raw output – Input 2**
```json
{
  "vendor": "Acme Cloud Services",
  "due_date": "2026-12-01",
  "amount_due": 1299.50,
  "currency": "USD"
}
```

**Raw output – Input 3**
```json
{
  "merchant": "Blue Bottle",
  "date": "2026-11-15",
  "amount": 350,
  "currency": "INR"
}
```

**Raw output – Input 4**
```json
{
  "recipient": "Alex Mercer",
  "date": null,
  "refund_amount": 19.99,
  "currency": "EUR"
}
```

**Raw output – Input 5**
```json
{
  "service": "Spotify Family",
  "date": "2026-11-03",
  "amount": 16.99,
  "currency": "USD"
}
```

### 4.4 Attempt 2: Explicit schema, rules, and one example

**Prompt**

```text
You are a transaction information extraction assistant.

Extract transaction information and return ONLY valid JSON.
Do not include Markdown code fences or explanations.

Follow this exact schema and use these exact keys:
{
  "name": "string or null",
  "date": "YYYY-MM-DD or null",
  "amount": 0.0,
  "currency": "USD, EUR, or INR"
}

Rules:
1. Put the person or vendor name in the name field.
2. Convert dates into YYYY-MM-DD format.
3. If the date is missing, use JSON null.
4. The amount must be a JSON number, not a string.
5. Do not include currency symbols or commas in the amount.
6. Use the three-letter currency code in the currency field.
7. Use the same four keys for every input.

Example:
Input: "Paid ₹500 to Zomato on 02/10/2026 for lunch."
Output: {"name":"Zomato","date":"2026-10-02","amount":500,"currency":"INR"}

Input: "<INPUT>"
```

**Raw output – Input 1**
```json
{"name":"Priya","date":"2026-11-24","amount":45,"currency":"USD"}
```

**Raw output – Input 2**
```json
{"name":"Acme Cloud Services","date":"2026-12-01","amount":1299.50,"currency":"USD"}
```

**Raw output – Input 3**
```json
{"name":"Blue Bottle","date":"2026-11-15","amount":350,"currency":"INR"}
```

**Raw output – Input 4**
```json
{"name":"Alex Mercer","date":null,"amount":19.99,"currency":"EUR"}
```

**Raw output – Input 5**
```json
{"name":"Spotify Family","date":"2026-11-03","amount":16.99,"currency":"USD"}
```

### 4.5 Validation results

For Attempt 1, all five responses are syntactically valid JSON and contain the extracted information, but they do not use a consistent set of field names. They therefore do not match the exact target schema.

For Attempt 2, each response uses the same four keys, valid JSON types, and the required date format. The explicit schema and rule list improve conformance to the required structure in this test.

| Test input | Attempt 1 valid JSON? | Attempt 1 exact schema? | Attempt 2 valid JSON? | Attempt 2 exact schema and values? |
|---|---|---|---|---|
| 1 | Yes | No | Yes | Yes |
| 2 | Yes | No | Yes | Yes |
| 3 | Yes | No | Yes | Yes |
| 4 | Yes | No | Yes | Yes |
| 5 | Yes | No | Yes | Yes |

| Measure | Attempt 1 | Attempt 2 |
|---|---:|---:|
| Syntactically valid JSON | 5/5 (100%) | 5/5 (100%) |
| Exact schema match | 0/5 (0%) | 5/5 (100%) |
| Fully correct structured outputs | 0/5 (0%) | 5/5 (100%) |

**Success-rate calculation for the required schema:**

`Success rate = (fully correct outputs / total test inputs) × 100`

- Attempt 1: `(0 / 5) × 100 = 0%` for exact-schema success.
- Attempt 2: `(5 / 5) × 100 = 100%` for exact-schema success.

**Analysis:** The simple prompt produced valid JSON, but the field names varied (`person`, `vendor`, `merchant`, `recipient`, and `service`), so a program expecting the exact `name` key could not reliably consume the results. The second prompt specified exact keys, types, date formatting, null handling, and an example; all five test outputs matched the target schema. The result is limited to these five inputs and does not prove that every future input will succeed. JSON mode or a structured-output API feature was not tested.

---

## 5. Final Takeaways

- **Zero-shot vs. few-shot:** Both methods achieved 5/5 exact matches on this small ticket set. Few-shot examples clarified the intended labels, but they did not improve the measured score because the zero-shot prompt was already successful.
- **Direct vs. step-by-step prompting:** Both prompts returned the correct mathematical answer of `$30.50`. Step-by-step prompting made the intermediate calculations easier to inspect, but it did not improve final-answer accuracy in this example.
- **Structured output:** The simple prompt returned valid JSON but inconsistent keys. Explicit schema instructions, exact field names, type rules, date normalization, null handling, and a format example produced 5/5 exact-schema matches in the tested cases.

## 6. Conclusion

The experiments show that prompt design should match the intended task. Examples can communicate classification patterns, step-by-step instructions can make calculations easier to audit, and an explicit schema can make generated JSON more consistent for downstream use. The results are based on a small manual test set, so more inputs and repeated runs would be needed to make stronger claims about general reliability.
