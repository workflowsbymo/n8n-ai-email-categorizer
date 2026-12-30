# AI Email Categorizer (n8n)

An n8n workflow that reads every new Gmail message, asks AI to put it in one of four categories, and cleans the inbox automatically. Sales pitches, sponsorship requests and invoices get labelled, marked read and archived. Emails from real people stay in the inbox, unread, so they get seen.

![Workflow canvas](images/1-full-workflow.jpg)

## The problem

For most small business owners, the inbox is the bottleneck. Real messages from clients, leads and recruiters sit between cold pitches, sponsorship offers and billing notices. Each one has to be opened just to decide it can be ignored. That's time spent sorting instead of replying, and a real lead can get buried.

## What it does

| Category | What counts | What happens |
| --- | --- | --- |
| Sponsorship Requests | Brands or agencies offering to sponsor or collaborate | Labelled, marked read, archived |
| People Selling Me Stuff | Cold pitches, SEO/marketing offers, tool sales | Labelled, marked read, archived |
| Invoices & Receipts | Invoices, receipts, payment confirmations | Labelled, marked read, archived |
| Worthwhile | Clients, leads, recruiters, interviews, friends, failed payments, overdue bills, paused accounts, anything that may need a reply | Labelled, **stays in the inbox, unread** |

If the AI isn't sure, the email goes to **Worthwhile**. The workflow would rather leave an email in the inbox than hide a real one.

## How it works

1. **Gmail Trigger:** checks for new mail every minute and passes on the full message.
2. **Skip my own emails:** a filter drops anything sent from my own address, so the workflow never loops on itself.
3. **Classify email (OpenAI, gpt-4o-mini):** reads the sender, subject and the first 3,000 characters of the body. It returns JSON: `{"category": "...", "reason": "..."}`.
4. **Check category (Code):** the AI's answer is checked, not trusted blindly. The code reads the reply, strips any stray formatting and confirms the category is one of the four allowed names. Anything unexpected becomes `Worthwhile`. A billing problem (failed payment, overdue bill, paused account) that the AI files under Invoices & Receipts is moved to `Worthwhile`, so it is never archived.
5. **Route by category (Switch):** sends each email down one of four branches.
6. **Gmail actions:** add the label. For the three low-value categories it also marks the email read and removes it from the inbox.
7. **Alert me: not labelled:** if Gmail cannot add a label after three tries, the email is left where it is and I get an alert with a link to it.

![Close-up of the steps](images/2-workflow-close-up.jpg)

![AI prompt and output](images/2-openai-node-prompt-output.png)
![Switch routes](images/3-switch-node-routes.png)

### Why a Code node checks the AI

The AI's output had two real problems during testing. The newer n8n OpenAI node puts the reply in a different place in its output, so the first test email was silently filed as Worthwhile. Some replies also came wrapped in markdown code fences even with JSON output turned on. The Code node handles both cases. Whatever the AI returns, the workflow only ever acts on one of four known categories.

### Found while running live

I ran the first version live for a week. It sorted 114 emails without a failed run, but two of them were filed wrong in a way that matters: a failed payment and a paused account were labelled Invoices & Receipts, marked read and archived.

Two changes fixed that: the prompt now says billing problems need action, and the Code node enforces it whatever the AI answers. The same two emails were sent again and both stayed in the inbox.

![Failed payment before and after](images/3-failed-payment-before-after.jpg)

### When something goes wrong

| Problem | What happens |
| --- | --- |
| The AI call fails | Tried 3 times, then the email is labelled Worthwhile and stays in the inbox |
| The AI answer is cut off, empty or not one of the four categories | Worthwhile, stays in the inbox |
| Email has no sender, no subject or an empty body | Still sorted; an empty email stays in the inbox |
| Email is HTML only | The text is taken out of the HTML and sorted |
| Email text tells the AI how to file it | Treated as part of the email, not as an instruction |
| Gmail cannot add the label | Tried 3 times, email left in place, alert sent. Other emails in the same batch still go through |

## Test results

**30 December 2026:** 27 demo emails were run through a copy of this workflow with real AI calls and real Gmail labels. All 27 were handled as expected. The checking code was also run against 35 good, broken and missing AI answers, and all 35 passed.

![Test results](images/4-test-results.jpg)

**22 December 2026, first version:**

Seven test emails were sent from a separate sender address.

| Test | Email | Expected | Result | Archived | Read |
| --- | --- | --- | --- | --- | --- |
| A | Skincare brand offering to sponsor a post | Sponsorship Requests | Pass | Yes | Yes |
| B | SEO agency selling packages | People Selling Me Stuff | Pass | Yes | Yes |
| C | Invoice #1042, NGN 85,000 due 30 Dec | Invoices & Receipts | Pass | Yes | Yes |
| D | Clinic owner asking about automation services | Worthwhile | Pass | No | No |
| E | "hey – are you free tomorrow?" | Worthwhile (unsure → keep) | Pass | No | No |
| F | Interview invitation for a job application | Worthwhile | Pass | No | No |
| G | "50 AI tools for $29 today only" | People Selling Me Stuff | Pass | Yes | Yes |
| – | Email sent from my own address | Ignored | Pass (stopped at the filter, no AI call) | – | – |

Tests A–E were run one at a time in the editor. F and G ran **live**: the workflow picked them up automatically from the Gmail trigger, about 15 seconds to 1 minute after they arrived. Each run finishes in about 3–4 seconds.

![Labels with test emails](images/4-gmail-labels-test-emails.png)
![Only worthwhile emails left in the inbox](images/5-inbox-worthwhile-only.png)
![Executions](images/6-executions-list.png)
![Live trigger runs](images/7-live-trigger-run.png)

## Set it up yourself

1. In Gmail, create four labels: `Sponsorship Requests`, `People Selling Me Stuff`, `Invoices & Receipts`, `Worthwhile`.
2. In n8n, go to **Workflows → Import from File** and choose `workflow.json`.
3. Connect your own **Gmail** and **OpenAI** credentials on every node that asks for one.
4. In the **Skip my own emails** and **Alert me: not labelled** nodes, replace `your-email@example.com` with your address.
5. In each **Add label** node, pick the matching label from the dropdown. That replaces the `REPLACE_WITH_..._LABEL_ID` placeholders.
6. Send yourself a test from another address, check the result, then activate.

To use your own categories, edit the category list in the **Classify email** prompt, the `allowed` list in **Check category**, and the routes in **Route by category**.

## Built with

n8n Cloud · Gmail · OpenAI gpt-4o-mini · JavaScript (Code node)
