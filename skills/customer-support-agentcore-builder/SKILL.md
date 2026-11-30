---
name: customer-support-agentcore-builder
description: Build and deploy a customer support chatbot on Amazon Bedrock AgentCore that answers FAQs from a reference document, collects bug reports over several turns and files a structured ticket, and hands off to a human when it can't resolve the request. Use this skill whenever the user wants a support bot, helpdesk agent, FAQ assistant, bug-report intake agent, or human-handoff flow on AWS, Bedrock AgentCore, AgentCore Gateway or Bedrock Evaluations, even if they only say "customer support agent on AWS" or "chatbot that files tickets".
---

# Customer Support Agent on Amazon Bedrock AgentCore

Guides the user through building a single conversational support agent that routes each message into one of three flows, then testing it and cleaning up.

**Author:** Miracle Maduabuchi (TLSF). Based on a working AgentCore support-agent build.

## The three flows

| Flow | Trigger | Behavior |
|---|---|---|
| FAQ answering | Question covered by the reference FAQ | Answer only from the FAQ document. Never invent policy. |
| Bug-report collection | User reports something broken | Collect all required details over several turns, confirm them, then call the `create_bug_report` tool once. |
| Human hand-off | Out of scope, sensitive, or unresolved | Say plainly that a human will take over, summarize the case, and stop trying to solve it. |

## Before you start: confirm with the user

Ask for anything missing, in one short batch:
1. Product or business the bot supports, and where the FAQ content lives
2. Bug-report fields they need (defaults in `references/system-prompt-template.md`)
3. What should trigger a human hand-off, and how a human receives it
4. AWS account ready: credentials configured, region (default `us-east-1`), Bedrock model access enabled for the chosen model (default `us.amazon.nova-pro-v1:0`)

Warn the user that deployed resources (Lambda, DynamoDB, Gateway, harness, evaluations) can incur AWS charges, and get a clear yes before creating anything.

## Project layout to create

```
support-agent/
├── cloudformation/        # tool stack: Lambda + DynamoDB + IAM (+ S3 and eval role for testing)
├── setup_gateway.py       # provisions the AgentCore Gateway
├── create_harness.py      # creates the AgentCore harness
├── chat.py                # local chat client for iteration
├── cleanup_agentcore.py   # tears down everything this project created
├── system_prompt.txt      # routing and behavior
├── faq.md                 # reference FAQ document
├── .env.example           # variable names only, never real values
└── .gitignore
```

## Workflow

### 1. FAQ document
Write or import `faq.md` as short question-and-answer entries with clear headings. Tell the user the bot can only be as accurate as this file. Flag any FAQ answer that mentions prices, deadlines or legal terms for the user to verify.

### 2. Bug-report tool stack
Create a CloudFormation template with a Lambda function behind a `create_bug_report` tool, a DynamoDB table for tickets, and a least-privilege IAM role (Lambda may write to that one table and nothing else). Define a strict input schema so the tool rejects incomplete reports. Return a ticket ID the bot can read back to the user.

### 3. Gateway
Write `setup_gateway.py` to provision an AgentCore Gateway and register the Lambda as a tool. Read all names, ARNs and region from environment variables. Print the resulting identifiers for the user to copy into `.env`.

### 4. System prompt
Start from `references/system-prompt-template.md`. The prompt must state: routing rules, FAQ-only answering, which fields to collect before ticket creation, one question at a time, confirmation before filing, and exact hand-off triggers.

### 5. Harness and local chat
Write `create_harness.py` to create the AgentCore harness with the model, the system prompt and the gateway tool. Write `chat.py` as a simple loop that keeps one session ID across turns so multi-turn collection works. Run through these scenarios yourself:
- An FAQ question, an out-of-FAQ question, and a vague bug report that needs follow-up
- A user who gives details out of order
- A user who asks for a human immediately

### 6. Evaluation
Generate an evaluation dataset (FAQ, bug-report and hand-off cases, including ambiguous ones) and score the agent with Amazon Bedrock Evaluations. Report results plainly, including failures. Fix the system prompt or tool schema, then rerun.

### 7. Cleanup
Write `cleanup_agentcore.py` to remove the harness, gateway and tool resources this project created. Run it only after the user confirms, and tell them what will be deleted first.

## Rules

- AgentCore and Bedrock APIs change. Before writing any AWS call, check the current AWS documentation instead of relying on memory, and say so if you could not verify a call.
- Never hardcode account IDs, ARNs, keys or URLs. Use environment variables and an `.env.example`.
- Never claim something is deployed or working until you have seen it run. Report errors as they are.
- Do not run create or delete commands without the user's confirmation.
- Keep the bot's answers grounded: if the FAQ doesn't cover it, route to hand-off, don't guess.
