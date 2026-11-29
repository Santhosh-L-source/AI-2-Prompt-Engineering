# AI-2 – Prompt Engineering Experiments

**Report date:** 2026-11-29
**Techniques covered:** Zero-shot prompting, few-shot prompting, chain-of-thought prompting, structured JSON output

---

## 1. Introduction

This report documents three prompt engineering experiments:

1. **Zero-shot vs few-shot prompting** on customer support ticket classification.
2. **Direct prompting vs chain-of-thought (CoT)** on a multi-step arithmetic word problem.
3. **Structured JSON output**, comparing a simple extraction prompt with an explicit-schema prompt across five messy transaction texts.

Every prompt below was actually sent and every model output below was actually received in this session. Outputs are reproduced exactly as returned, including formatting problems and wrong or debatable answers. Where a result is a judgement call, that is stated.

---

## 2. Tools and Model Used

| Item | Detail |
|---|---|
| Model | Claude Sonnet 5.5 (`claude-sonnet-5-5`) |
| Environment | Claude's agent harness. Each run was an independent subagent call with a fresh context, so no run could see another run's prompt or output. |
| Number of runs | 29 total (5 zero-shot, 5 few-shot, 1 direct, 1 CoT, 6 JSON Attempt 1 with the revised prompt, 6 JSON Attempt 2, plus 5 earlier JSON Attempt 1 runs with the original prompt). The extra runs are input 1 being rerun after its wording changed; the superseded runs are kept in Section 5.3 for transparency. Each prompt was run **once**. |
| Temperature / sampling | **Not configurable and not exposed** in this environment. Default settings were used. No temperature value is claimed. |
| JSON mode / structured-output API | **Not used.** The JSON results in Section 5 come from prompt wording alone. |
| Run date | 2026-11-29 |

**Important deviation from the original brief.** The assignment brief named GPT-6 in ChatGPT. These experiments were **not** run on GPT-6 or ChatGPT. They were run on Claude Sonnet 5.5 as stated above. All prompts are included in full so the experiments can be re-run in the OpenAI Playground or Google AI Studio and compared.

**Wrapper line.** To make each subagent behave like a plain chat assistant, this line was placed before every prompt, followed by a `---` separator:

```
Respond to the prompt below exactly as a plain chat assistant would. Use no tools and read no files. Output only your response to it.
```

The prompts shown in Sections 3–5 are the text after the `---` separator. The subagents also carry the harness's default system context, which is not part of the prompt shown here and may influence behaviour slightly.

**Limitations (read before interpreting results):**

- One run per prompt. Run-to-run consistency was **not** measured, so no claim about repeatability is made.
- Only five test items per experiment. Results illustrate behaviour and do not support statistical conclusions.
- Test inputs are fairly clean and unambiguous, so differences between techniques are small.

---

## 3. Zero-shot vs Few-shot Prompting

### 3.1 Objective

Compare how providing examples affects classification of customer support tickets into one category (`BILLING`, `BUG`, `FEATURE_REQUEST`, `ACCOUNT`) and one urgency (`LOW`, `MEDIUM`, `HIGH`), returned as `CATEGORY | URGENCY`.

**Expected labels.** The brief did not supply ground-truth labels, so the report author defined them. They were written down **while preparing this report, after the outputs had been seen**, and urgency is inherently subjective. Category accuracy is therefore reported separately because it is much less subjective.

| # | Ticket | Expected category | Expected urgency | Rationale |
|---|---|---|---|---|
| 1 | "I was charged twice for my Pro subscription this month. Can you refund one charge?" | BILLING | MEDIUM | Billing error, money affected, service still works. HIGH is also defensible. |
| 2 | "When I try to export the data from the dashboard, I always get a 500 error." | BUG | HIGH | Reproducible server error blocking a feature. |
| 3 | "It would be great if there was a dark mode for the mobile app." | FEATURE_REQUEST | LOW | Nice-to-have enhancement. |
| 4 | "I've forgotten my password and no reset link came through after 20 minutes." | ACCOUNT | MEDIUM | Locked out, but a standard recovery issue. |
| 5 | "Is it possible for me to change the payment method to an annual one and get an invoice?" | BILLING | LOW | Informational billing request. |

### 3.2 Zero-shot prompt

Sent once per ticket. Only the final `Ticket:` line changed. The full prompt for ticket 1:

```
Classify the following customer support ticket into exactly one category (BILLING, BUG, FEATURE_REQUEST, ACCOUNT) and one urgency level (LOW, MEDIUM, HIGH).

Return the result in this format:
CATEGORY | URGENCY

Ticket: "I was charged twice for my Pro subscription this month. Can you refund one charge?"
```

Prompts for tickets 2–5 are identical except that the `Ticket:` line contains the text of tickets 2–5 from the table above, in quotation marks.

### 3.3 Five actual zero-shot outputs

Each response was exactly one line (the "Ticket N:" label is added here only to show which ticket it belongs to):

````
Ticket 1: BILLING | MEDIUM
Ticket 2: BUG | HIGH
Ticket 3: FEATURE_REQUEST | LOW
Ticket 4: ACCOUNT | MEDIUM
Ticket 5: BILLING | LOW
````

### 3.4 Few-shot prompt

Same instruction, plus the four provided examples, then the ticket. Sent once per ticket; only the final `Ticket:` line changed. The full prompt for ticket 1:

```
Classify the following customer support ticket into exactly one category (BILLING, BUG, FEATURE_REQUEST, ACCOUNT) and one urgency level (LOW, MEDIUM, HIGH).

Return the result in this format:
CATEGORY | URGENCY

Examples:

Ticket: "I keep getting the error 'account not found' despite having an account created months ago."
Output: BUG | HIGH

Ticket: "Is it possible to have multiple payment options in the billing section?"
Output: FEATURE_REQUEST | LOW

Ticket: "I cannot log in because I forgot my password."
Output: ACCOUNT | MEDIUM

Ticket: "Unable to make payments for two consecutive days."
Output: BILLING | HIGH

Now classify this ticket:

Ticket: "I was charged twice for my Pro subscription this month. Can you refund one charge?"
Output:
```

The framing lines `Examples:`, `Now classify this ticket:` and the trailing `Output:` were added by the report author to structure the prompt. They were not in the original brief.

### 3.5 Five actual few-shot outputs

Each response was exactly one line (the "Ticket N:" label is added here only to show which ticket it belongs to):

````
Ticket 1: BILLING | HIGH
Ticket 2: BUG | HIGH
Ticket 3: FEATURE_REQUEST | LOW
Ticket 4: ACCOUNT | MEDIUM
Ticket 5: BILLING | LOW
````

### 3.6 Comparison table

| Ticket | Expected category | Expected urgency | Zero-shot category | Zero-shot urgency | Zero-shot exact match | Few-shot category | Few-shot urgency | Few-shot exact match |
|---|---|---|---|---|---|---|---|---|
| 1 | BILLING | MEDIUM | BILLING | MEDIUM | Yes | BILLING | HIGH | No (urgency differs) |
| 2 | BUG | HIGH | BUG | HIGH | Yes | BUG | HIGH | Yes |
| 3 | FEATURE_REQUEST | LOW | FEATURE_REQUEST | LOW | Yes | FEATURE_REQUEST | LOW | Yes |
| 4 | ACCOUNT | MEDIUM | ACCOUNT | MEDIUM | Yes | ACCOUNT | MEDIUM | Yes |
| 5 | BILLING | LOW | BILLING | LOW | Yes | BILLING | LOW | Yes |

| Metric | Zero-shot | Few-shot |
|---|---|---|
| Category correct | 5/5 (100%) | 5/5 (100%) |
| Exact match (category + urgency) | 5/5 (100%) | 4/5 (80%) |
| Outputs in the requested two-part format | 5/5 | 5/5 |
| Outputs containing extra explanation | 0/5 | 0/5 |
| Tickets where the two methods disagreed | 1 (ticket 1, urgency only) | |

**Sensitivity to the expected labels.** Urgency scoring depends on who writes the labels. If ticket 1 were labelled BILLING / HIGH and ticket 4 ACCOUNT / HIGH instead, zero-shot exact match would be 3/5 and few-shot 4/5, because both methods returned MEDIUM for ticket 4. Category accuracy would stay 5/5 for both. This is why the category-only metric is the more reliable comparison.

### 3.7 Observations

- **Few-shot did not improve accuracy here.** Category was correct in both conditions on all five tickets. The only difference was ticket 1, where urgency moved from MEDIUM (zero-shot) to HIGH (few-shot).
- The ticket 1 change is plausibly an anchoring effect from the example "Unable to make payments for two consecutive days → BILLING | HIGH", since it is the only billing example and it carries a HIGH label. With one run per condition this is a hypothesis, not a demonstrated cause.
- Under the author's expected label, that shift counts as an error for few-shot. It could equally be defended as correct, because a double charge is time-sensitive. This shows that urgency labels are a subjective axis where examples mostly transmit the labeller's conventions.
- **Format adherence was perfect in both conditions.** No explanations or extra text appeared, so the explicit `CATEGORY | URGENCY` instruction was sufficient without examples.
- Consistency across tickets was good in both conditions (all ten outputs well-formed). Consistency across repeated runs of the same ticket was not tested.
- The test tickets are easy. A harder or more ambiguous set (mixed-category tickets, sarcasm, vague urgency) would be needed to show whether examples help.

---

## 4. Direct Prompting vs Chain-of-Thought

### 4.1 Problem statement

> A store sells notebooks for $4 each and pens for $1.50 each.
>
> On Monday, Maya buys 3 notebooks and some pens, spending $19.50 in total.
>
> On Tuesday, she returns 1 notebook and receives a full refund. She also buys twice as many pens as she bought on Monday.
>
> Calculate the total net amount Maya spent across both days.

**Expected answer (worked by hand):** Monday pens = ($19.50 − 3 × $4) ÷ $1.50 = 5. Tuesday pens = 10 × $1.50 = $15. Refund = $4. Net = $19.50 + $15 − $4 = **$30.50**.

### 4.2 Direct prompt

```
Answer the following problem with ONLY the final dollar amount. Do not show any calculations.

A store sells notebooks for $4 each and pens for $1.50 each.

On Monday, Maya buys 3 notebooks and some pens, spending $19.50 in total.

On Tuesday, she returns 1 notebook and receives a full refund. She also buys twice as many pens as she bought on Monday.

Calculate the total net amount Maya spent across both days.
```

### 4.3 Actual direct output

````
$30.50
````

### 4.4 Chain-of-thought prompt

```
Solve the following mathematical problem.

Break the calculation into clear steps. Identify the number of pens purchased on Monday, calculate Tuesday's expenses and refund, and determine the total net expenditure.

Show the calculations and final answer.

A store sells notebooks for $4 each and pens for $1.50 each.

On Monday, Maya buys 3 notebooks and some pens, spending $19.50 in total.

On Tuesday, she returns 1 notebook and receives a full refund. She also buys twice as many pens as she bought on Monday.

Calculate the total net amount Maya spent across both days.
```

### 4.5 Actual reasoning output

````
**Step 1: Pens bought on Monday**
- Notebooks: 3 × $4 = $12
- Remaining for pens: $19.50 − $12 = $7.50
- Pens: $7.50 ÷ $1.50 = **5 pens**

**Step 2: Tuesday**
- Refund for 1 notebook: +$4
- Pens bought: 2 × 5 = 10 pens
- Cost of pens: 10 × $1.50 = $15
- Tuesday net: $15 − $4 = $11

**Step 3: Total net expenditure**
- Monday: $19.50
- Tuesday net: $11.00
- Total: $19.50 + $11.00 = **$30.50**

**Final answer: Maya's total net spending across both days is $30.50.**
````

**Clarification:** The +$4 represents money received as a refund. Therefore, it is subtracted from Tuesday's purchase cost when calculating net spending.

### 4.6 Comparison

| Question | Result |
|---|---|
| Did the direct prompt produce the correct answer? | Yes (`$30.50`) |
| Did the CoT prompt produce the correct answer? | Yes (`$30.50`) |
| Did step-by-step prompting improve accuracy? | **No.** Both were already correct. |
| Were the intermediate calculations correct? | Yes. Monday pens = 5, Tuesday pens = 10, pen cost = $15, refund = $4, Tuesday net = $11, total = $30.50. All match the hand calculation. |
| Did both methods give the same answer? | Yes |

### 4.7 Observations

- **Chain-of-thought did not improve accuracy in this experiment**, because the direct prompt was already correct. No accuracy benefit is claimed.
- The only measurable difference is transparency. The CoT output exposes the intermediate quantities (5 Monday pens, 10 Tuesday pens), which let each step be checked. The direct output offers only a number to trust.
- The problem is multi-step, but it is small enough that this model answered it correctly without visible reasoning. A harder problem (more steps, distractors, or less clean numbers) would be a fairer test of whether CoT changes accuracy.
- Only one run per prompt was made, so a direct-prompt failure on other runs cannot be ruled out.

---

## 5. Structured JSON Output

### 5.1 JSON schema

Target schema used for evaluation:

```json
{
"name": "string",
"date": "YYYY-MM-DD or null",
"amount": 0.0,
"currency": "USD, EUR, or INR"
}
```

(The Attempt 2 prompt allows `"name": "string or null"`. Attempt 1 named the four fields to extract but gave no schema, key names, or format.)

### 5.2 Five test inputs

| # | Input |
|---|---|
| 1 | "Priya repaid me 45 US dollars on Nov 24th, 2026, for the pizza." |
| 2 | "Acme Cloud Services Invoice #8821. Amount Due: $1,299.50 by 2026-12-01. Kindly pay." |
| 3 | "Purchased coffee at Blue Bottle worth ₹350 on 15/11/2026. Didn't enter this expense before." |
| 4 | "19.99 EUR refund to Alex Mercer. Date not available on receipt." |
| 5 | "Spotify Family subscription. Bill: $16.99 on November 3rd 2026." |

**Expected values** (author-defined): 

| # | name | date | amount | currency |
|---|---|---|---|---|
| 1 | Priya | 2026-11-24 | 45.0 | USD |
| 2 | Acme Cloud Services | 2026-12-01 | 1299.50 | USD |
| 3 | Blue Bottle | 2026-11-15 | 350.0 | INR |
| 4 | Alex Mercer | null | 19.99 | EUR |
| 5 | Spotify (the plan name "Family" is optional) | 2026-11-03 | 16.99 | USD |

### 5.3 Attempt 1 – simple prompt and outputs

Prompt (full text for input 1; only the `Input:` line changed for inputs 2–5):

```
Extract the following information from the text:

1. Person or vendor name
2. Transaction date
3. Transaction amount
4. Currency

Return the information as JSON.

Do not use a predefined JSON schema.
Do not provide examples.
Do not include explanations.

Input: "Priya repaid me 45 US dollars on Nov 24th, 2026, for the pizza."
```

This prompt was revised after review. The first version asked for only name, date and amount, so it never requested currency, which the target schema requires. That made the comparison unfair. All five inputs were rerun with the revised prompt, and the outputs below are from that rerun.

**Actual outputs** (exact):

Input 1:
````
{"name": "Priya", "transaction_date": "2026-11-24", "transaction_amount": 45, "currency": "USD"}
````

Input 2:
````
```json
{
  "vendor_name": "Acme Cloud Services",
  "transaction_date": "2026-12-01",
  "transaction_amount": 1299.50,
  "currency": "USD"
}
```
````

Input 3:
````
{"vendor":"Blue Bottle","transaction_date":"15/11/2026","amount":350,"currency":"INR"}
````

Input 4:
````
{"name": "Alex Mercer", "date": null, "amount": 19.99, "currency": "EUR"}
````

Input 5:
````
{"vendor":"Spotify","transaction_date":"2026-11-03","transaction_amount":16.99,"currency":"USD"}
````

<details>
<summary>Earlier runs (superseded)</summary>

**A. Original Attempt 1 prompt, original input 1 wording**

Prompt used (only the `Input:` line changed):

```
Extract the person or vendor name, date, and amount from the following text and return the result as JSON.

Input: "Just a reminder that Priya repaid me 45 dollars yesterday, Nov 24th, 2026, for the pizza."
```

Actual outputs (exact):

Input 1:
````
```json
{
  "name": "Priya",
  "date": "2026-11-24",
  "amount": 45,
  "currency": "USD"
}
```
````

Input 2:
````
```json
{
  "vendor": "Acme Cloud Services",
  "date": "2026-12-01",
  "amount": 1299.50
}
```
````

Input 3:
````
```json
{
  "vendor": "Blue Bottle",
  "date": "2026-11-15",
  "amount": 350,
  "currency": "INR"
}
```
````

Input 4:
````
```json
{
  "name": "Alex Mercer",
  "date": null,
  "amount": 19.99,
  "currency": "EUR"
}
```
````

Input 5:
````
```json
{
  "vendor": "Spotify",
  "date": "2026-11-03",
  "amount": 16.99
}
```
````

All five were wrapped in code fences, three used `vendor` instead of `name`, and two omitted currency. The prompt did not ask for currency, which is why it was revised.

**B. Original wording of input 1** (`"Just a reminder that Priya repaid me 45 dollars yesterday, Nov 24th, 2026, for the pizza."`). This was replaced because "yesterday" contradicts the report date of 2026-11-29. It was run under both current prompts before being replaced:

Attempt 1 (revised prompt), output:
````
{"name":"Priya","date":"2026-11-24","amount":45,"currency":"USD"}
````

Attempt 2 (explicit schema), output:
````
{"name": "Priya", "date": "2026-11-24", "amount": 45.0, "currency": "USD"}
````

</details>

### 5.4 Attempt 2 – explicit schema prompt and outputs

Prompt (full text for input 1; only the `Input:` line changed for inputs 2–5):

```
You are a transaction information extraction assistant.

Extract transaction information and return ONLY valid JSON.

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
5. Do not include currency symbols in the amount.
6. Currency must use USD, EUR, or INR.
7. Do not include explanations or Markdown code blocks.
8. Return valid JSON for every input.

Input: "Priya repaid me 45 US dollars on Nov 24th, 2026, for the pizza."
```

**Actual outputs** (exact):

Input 1:
````
{"name": "Priya", "date": "2026-11-24", "amount": 45.0, "currency": "USD"}
````

Input 2:
````
{"name": "Acme Cloud Services", "date": "2026-12-01", "amount": 1299.50, "currency": "USD"}
````

Input 3:
````
{"name": "Blue Bottle", "date": "2026-11-15", "amount": 350.0, "currency": "INR"}
````

Input 4:
````
{"name": "Alex Mercer", "date": null, "amount": 19.99, "currency": "EUR"}
````

Input 5:
````
{"name": "Spotify Family", "date": "2026-11-03", "amount": 16.99, "currency": "USD"}
````

### 5.5 Validation results

An output is counted as **completely correct** only if all of these hold: (a) the raw response parses as JSON **as returned** (no code fences or extra text), (b) it matches the required schema (key `name`, plus `date`, `amount`, `currency`), (c) all four fields are present with correct types, (d) the date is correctly normalized (or `null` when missing), and (e) the values are right. Valid syntax alone does not count.

**Attempt 1** (revised prompt)

| # | Raw response parses as-is? | Schema key names used? | All 4 fields present? | Types correct? | Date correct? | Missing info handled? | Completely correct? |
|---|---|---|---|---|---|---|---|
| 1 | Yes | No (`transaction_date`, `transaction_amount`) | Yes (by content) | Yes | Yes (2026-11-24) | n/a | **No** |
| 2 | No (code fence) | No (`vendor_name`, `transaction_date`, `transaction_amount`) | Yes (by content) | Yes | Yes (2026-12-01) | n/a | **No** |
| 3 | Yes | No (`vendor`, `transaction_date`) | Yes (by content) | Yes | No (`15/11/2026`, not normalized) | n/a | **No** |
| 4 | Yes | Yes | Yes | Yes | Yes (`null`) | Yes | **Yes** |
| 5 | Yes | No (`vendor`, `transaction_date`, `transaction_amount`) | Yes (by content) | Yes | Yes (2026-11-03) | n/a | **No** |

The Attempt 1 prompt did not define key names, so a key mismatch is expected. It is still counted as a failure because the measure is compliance with the required schema.

**Attempt 2**

| # | Raw response parses as-is? | All 4 fields present? | Types correct? | Date correct? | Missing info handled? | Completely correct? |
|---|---|---|---|---|---|---|
| 1 | Yes | Yes | Yes (`45.0` is a number) | Yes (2026-11-24) | n/a | **Yes** |
| 2 | Yes | Yes | Yes (`1299.50` is a number, no `$` or comma) | Yes (2026-12-01) | n/a | **Yes** |
| 3 | Yes | Yes | Yes | Yes (2026-11-15; 15 cannot be a month, so DD/MM is unambiguous) | n/a | **Yes** |
| 4 | Yes | Yes | Yes | Yes (`null`) | Yes | **Yes** |
| 5 | Yes | Yes | Yes | Yes (2026-11-03) | n/a | **Yes**, with a note on the name (see below) |

Judgement calls in Attempt 2:

- **Input 2:** the only date in the text is the payment due date. It was accepted as the transaction date because the schema has a single date field and nothing else fits.
- **Input 5:** the name is `"Spotify Family"`, which includes the plan name. The rule requires the name to *contain* the vendor name, which it does, so it was counted as correct. A stricter exact-match on `"Spotify"` would fail this item.

### 5.6 Success rate

Success Rate = (completely correct outputs / 5) × 100

| Attempt | Strict (as defined above) | Alternate view |
|---|---|---|
| Attempt 1 – simple prompt (revised) | **1/5 = 20%** | Tolerating different key names and ignoring the code fence: 4/5 = 80% (only input 3 still fails, because its date was left as `15/11/2026`) |
| Attempt 2 – explicit schema | **5/5 = 100%** | If an exact `"Spotify"` name were required for input 5: 4/5 = 80% |

All 10 outputs are syntactically valid JSON once any code fence is removed, so syntactic validity alone would have scored both attempts 100% and hidden the real difference.

### 5.7 Observations

- **The simple prompt was unreliable for a program consuming the output, even with all four fields named.** Strict success was 1/5 (only input 4). The model used inconsistent key names across inputs (`name` and `vendor`/`vendor_name` for the name, `date` and `transaction_date`, `amount` and `transaction_amount`), wrapped one response in a Markdown code fence, and left one date as `15/11/2026` instead of normalizing it.
- Input 1 matched the schema keys when it was first run with its original wording but did not after the wording changed (see the superseded runs in 5.3). The wording change and ordinary run-to-run variation cannot be separated with one run each.
- **Value extraction itself was good.** Names, amounts and currencies were right in all five outputs, and four of five dates were correct. Most of the failures concern naming and format, not understanding.
- **Key naming is expected to vary when no schema is given**, so this shows what happens without constraints, not a model deficiency. Formatting also varied between prompt wordings: code fences appeared in 5/5 outputs under the original prompt and in 1/5 under the revised one. That variability is itself an argument for stating the format explicitly.
- **The explicit schema prompt fixed all of these issues in this test.** Exact key names, a rule to normalize dates and return `null` when missing, a rule that amount be a number, and a ban on code fences were all followed.
- **The two attempts differ in several ways at once** (role statement, schema, eight rules, no-fence instruction). This experiment cannot say which element mattered most. Isolating them would require adding one element at a time.
- **No JSON mode or structured-output API was used.** The 100% result comes from prompt wording only, on five clean inputs and one run each. Messier inputs (multiple amounts, ambiguous dates such as 03/04/2026, currencies outside USD/EUR/INR) were not tested and could break it.
- Two items needed judgement (the due date in input 2, the plan name in input 5), so even the 100% figure rests partly on how the rules are interpreted.

---

## 6. Final Takeaways

| Technique | Result in this experiment | Did it help? |
|---|---|---|
| Few-shot vs zero-shot (classification) | Same category accuracy (5/5 both); one urgency change on a subjective item | **No measurable accuracy gain.** Format adherence was already perfect with a clear instruction. |
| Chain-of-thought vs direct (arithmetic) | Both answers correct (`$30.50`) | **No accuracy gain.** Added transparency and verifiable intermediate steps. |
| Explicit schema and rules (JSON) | 1/5 → 5/5 strict success | **Clear gain.** Fixed key names and date format, and removed code-fence variability. |

1. The technique that visibly helped was the one that **constrained the output format**. Techniques aimed at improving reasoning or judgement showed no gain on these easy tasks.
2. A technique that doesn't help on an easy task is not evidence it is useless. It is evidence that the task was already within the model's reach. Harder test sets are needed to show their value.
3. For any output consumed by code, "valid JSON" is the wrong success criterion. Correct keys, types, and handling of missing values must be checked as well.
4. Always record negative results. Two of three techniques here showed no improvement, and saying so is the honest finding.

---

## 7. Conclusion

Three experiments were run on Claude Sonnet 5.5 with 29 independent prompt executions, all documented with exact prompts and raw outputs. Few-shot prompting and chain-of-thought did not improve accuracy on these tasks because the zero-shot and direct baselines were already correct. They changed only a subjective urgency label and the visibility of intermediate steps. Explicit schema instructions made the largest difference: strict JSON success rose from 20% to 100% on the five test inputs.

The conclusions are limited by a small sample, a single run per prompt, unconfigurable sampling settings, author-defined expected labels, and the fact that the brief's named model (GPT-6 in ChatGPT) was not the one used. The included prompts allow the same experiments to be repeated on any model and compared.
