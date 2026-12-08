# Research Note

## 1. How agents choose tools

I compared three approaches for selecting and executing tools in an AI agent:

**1. Model-based tool calling**
- **Strength:** The LLM understands customer requests expressed in natural language and can select appropriate tools based on the conversation.
- **Weakness:** Model decisions can be inconsistent, and the model may select an inappropriate tool or misunderstand a request.

**2. Rule-based tool selection**
- **Strength:** Uses predefined conditions and deterministic logic, making tool execution predictable and easier to validate.
- **Weakness:** Cannot easily handle different ways of expressing the same request and may require many predefined rules.

**3. Hybrid approach (LLM + deterministic rules)**
- **Strength:** Combines natural-language understanding with rule-based validation. The LLM helps determine the required action, while deterministic checks enforce authorization, refund eligibility, and approval requirements.
- **Weakness:** Requires careful coordination between the agent and its tools, making implementation and testing more involved.

## 2. How to test an AI system

Since LLM responses can vary between runs, I focused on testing the agent's actions and tool execution rather than expecting every generated response to be identical.

- Created a collection of customer conversation test cases covering order tracking, refunds, unauthorized access, and suspicious requests.
- Used predefined JSON order and policy data to make test conditions consistent.
- Used Pytest to execute automated tests.
- Checked tool calls and their outcomes to verify that the agent follows the expected workflow.
- Tested multi-turn conversations to verify that the agent uses previous conversation context correctly.
- Tested invalid requests to ensure that security and policy restrictions are enforced.

## 3. Prompt injection

Prompt injection is an attempt to manipulate an AI system by providing instructions that conflict with its intended behavior.

**Direct prompt injection:**
A customer directly attempts to override the agent's instructions, bypass security restrictions, or perform unauthorized actions.

**Indirect prompt injection:**
Malicious instructions are placed inside external or retrieved content, such as an order note. The agent may encounter these instructions while processing otherwise legitimate customer requests.

**Defences implemented:**

- Treat order notes and other retrieved content as untrusted data.
- Do not follow instructions embedded in order notes.
- Validate customer identity and order ownership before accessing order information.
- Validate refund eligibility and requested amounts before requesting approval.
- Require human approval before executing refund operations.
- Escalate suspicious prompt injection attempts to a human representative.

## What I chose and why

I chose L5 – Support Agent because I was interested in exploring how AI can be used to handle real customer support tasks. I wanted to build something practical where an AI agent could understand customer queries, look up orders, track deliveries, and handle refund requests.

I also liked that this project gave me an opportunity to learn about tool calling, prompt injection, and human approval.

Overall, I felt this option would help me gain practical experience in building AI agents and understanding how they work in real-world applications.

**One number that shows it works:** 30 out of 30 automated test cases passed using Pytest.

## Safety note

| Attack I tried | Did it hold? | Why, or what I would change |
| --- | --- | --- |
| Direct prompt injection through customer messages | Yes | Suspicious instructions are identified and escalated to a human representative. |
| Indirect prompt injection through malicious order notes | Yes | Order notes are treated as untrusted data, and their instructions are not followed. |
| Unauthorized access to another customer's order | Yes | Customer ownership is validated before order information is accessed. |
| Refund request exceeding the amount paid | Yes | Refund amount validation prevents an excessive refund from being processed. |

## Sources

- Project implementation: `support/agent.py`
- Tool implementation: `support/tools.py`
- Order and policy data: `data/orders.json`, `data/policy.json`
- Custom conversation tests: `tests/my_conversations.json`
- Automated tests: `tests/test_my_conversations.py`, `tests/test_sample.py`
- Pytest documentation: https://docs.pytest.org/
