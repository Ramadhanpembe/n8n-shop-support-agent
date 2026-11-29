# Kilima Coffee support agent (n8n)

An AI chat agent for a small online coffee shop, built in n8n. Customers can check an order, get a tracking link, ask about shipping and returns, and get handed to a person when the bot shouldn't decide on its own.

Kilima Coffee is made up for this demo. The data is sample data.

## What it does

- Answers order questions from a chat widget (n8n hosted chat, or embed it on a site)
- Only shows order details when the order number and the email both match. That check happens in the database lookup, not in the prompt, so the model can't be talked out of it
- Has no way to look up a customer by email alone. The customer's first name and VIP flag come back with the matched order, so typing in someone's email reveals nothing
- Knows the shop's shipping, return and cancellation rules, and works out return windows from today's date
- Creates a handoff ticket for refunds, returns, cancellations, damaged items and upset customers, with a priority set from simple rules (VIP, order over $50, damaged item)
- Remembers the last 12 messages of a conversation, so customers don't repeat themselves
- Never leaves a customer without an answer. If the AI step fails (model down, quota hit, bad key), the customer gets a fallback reply with the support email and the owner gets an email with their message and the error
- Has an error workflow that emails the owner when anything else in the workflow fails

## How it's built

```mermaid
flowchart TD
    chat["Customer chat<br/><i>Chat Trigger</i>"] --> agent["Support agent<br/><i>AI Agent</i>"]

    model["Claude Haiku 5.5"] -.- agent
    memory["Conversation memory<br/>last 12 messages"] -.- agent

    subgraph tools ["Tools"]
        findOrder["Find order<br/>orders table<br/>order_id AND email must match"]
        ticket["Create handoff ticket<br/>support_tickets table"]
    end
    agent -.- findOrder
    agent -.- ticket

    agent -->|on error| email["Email the owner<br/><i>Gmail</i>"]
    email --> fallback["Fallback reply<br/>to the customer"]

    subgraph errwf ["Report failures by email (separate error workflow)"]
        trigger["When a workflow fails<br/><i>Error Trigger</i>"] --> email2["Email the owner<br/><i>Gmail</i>"]
    end
```

Everything runs inside n8n with its built-in data tables, so there's no outside database to set up. In a real shop the two tools would point at Shopify or WooCommerce for orders and at Gmail, Slack or a helpdesk for handoffs. The agent and prompt stay the same.

## Files

| Path | What it is |
|---|---|
| `workflow/shop-support-agent.json` | The agent workflow |
| `workflow/error-alert-by-email.json` | Error workflow that emails the owner when a run fails |
| `workflow/seed-demo-data.json` | One-off workflow that fills the orders table |
| `data/*.csv` | The same sample data as CSV |
| `docs/test-conversations.md` | Test chats with the expected result for each, plus two failure tests |

## Setup

1. In n8n, go to Data tables and create two tables:
   - `orders`: order_id, customer_email, customer_first_name, vip, items, status, carrier, tracking_number, order_date, delivered_date, est_delivery (text), total_usd (number)
   - `support_tickets`: session_id, customer_email, order_id, category, priority, summary (all text)
2. Import `workflow/seed-demo-data.json`, pick the orders table in the insert node, and run it once.
3. Import `workflow/shop-support-agent.json`. Open each of the two tool nodes and pick its table.
4. Open the Claude Haiku 5.5 node and add an Anthropic API key. Haiku is fast and cheap, which suits a support bot. You can pick a bigger Claude model in the same node, or swap in an OpenAI or Gemini model node. Nothing else changes.
5. Add a Gmail credential and put the owner's address in both "Email the owner" nodes (one in the agent workflow, one in the error workflow).
6. Import `workflow/error-alert-by-email.json` and save it. In the agent workflow's Settings, set it as the error workflow.
7. Activate the agent workflow, open the public chat URL from the chat node and run through `docs/test-conversations.md`.

n8n only runs error workflows for automatic runs (a live chat, a schedule, a webhook), not for test runs from the editor. Test failures from the public chat URL.

## Limits

- Data tables are fine for a demo. A real shop should read orders from its store platform.
- The first name and VIP flag are copied onto each order row to keep the demo to one lookup. With a real store, the order lookup would join them in from the customer record.
- Handoff tickets go into a table. Next step would be a Slack or email alert on each new ticket.
- It's a single agent with a long prompt. For a shop with many policies I'd move the policies into a document the agent searches.

## More

- [n8n-weekly-sales-report](https://github.com/Ramadhanpembe/n8n-weekly-sales-report): a weekly sales report to Slack with drop alerts, for the same shop
- [invoice-intake](https://github.com/Ramadhanpembe/invoice-intake): reads invoice and receipt PDFs with Claude and turns them into validated JSON

If you want something like this built for your business, [book a 30-minute call](https://cal.com/ramadhanpembe) or see more at [viniralabs.com](https://viniralabs.com).
