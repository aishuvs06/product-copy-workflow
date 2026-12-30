# Product copy with fact check (n8n)

An n8n workflow that drafts ad and social copy for a home appliance in English and Simplified Chinese, checks the draft against the product facts, and waits for a person to approve or reject it.

Built with AI assistance. It does not publish anything.

![Workflow](workflow.png)

## How it works

1. **Product brief**: a form takes the product name, facts, audience and tone.
2. **Write copy**: Gemini returns an ad headline, an ad description and two captions in a fixed format.
3. **Quality check**: code checks length limits, banned claims, that the Chinese caption contains Chinese text, and that every number in the copy appears in the product name or facts.
4. **Needs a rewrite?**: a failed draft goes back to the model once, with the list of problems.
5. **Human review**: a person sees the draft and any remaining problems, then approves or rejects it.
6. **Save to log**: the draft, problems, decision and notes go into an n8n data table.

![Review page](review.png)

## What I changed after testing

I tested the workflow with made-up products. In two runs, the model turned the target audience into a product claim, such as "Built for open-plan homes". The number check could not catch this, so I added a rule to the prompt:

> The audience tells you who to speak to. It is not a product fact.

I ran the same product again and the claim was gone. The human review step stays, because one clean run does not prove the mistake won't happen again.

## Run it

You need Node.js 24 and a Gemini API key.

```bash
npx n8n@2.50.21
```

1. Open http://localhost:5678 and create the local owner account.
2. Create a workflow, then use the three-dot menu beside its name to import `product-copy-workflow.json`.
3. Open **Gemini model**, add your API key as a credential, and pick a model.
4. Click **Execute** and fill in the form. The test form accepts one submission per click.

## Known limits

- The check catches invented numbers written as digits. It does not catch invented features ("washable filters") or numbers written as words. The human review step is there for those.
- Banned claims are checked in the English copy only, against a short word list.
- In my four test runs with Gemini, every first draft passed the code check. The rewrite step has only been tested with simulated model replies.
- The Chinese copy should be approved by a Chinese speaker before real use.
