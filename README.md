# Customer Support Agent

An AI-powered customer support agent developed for **Basket Lane** to automate customer service operations such as order lookup, delivery tracking, and refund requests while maintaining security, policy compliance, and human oversight.

## Project Overview

Traditional customer support systems often require manual intervention to handle routine customer queries. This project introduces an AI-powered customer support agent that understands customer requests, selects appropriate tools, retrieves order information, and handles eligible refund requests.

The system also incorporates security mechanisms to prevent unauthorized access, invalid refunds, and prompt injection attacks.

## Key Features

- **Order Lookup:** Retrieves order information using an order ID.
- **Delivery Tracking:** Provides delivery-related information to customers.
- **Refund Management:** Validates refund requests against order details and refund policies.
- **Human Approval:** Requires human approval before processing eligible refunds.
- **Customer Data Protection:** Prevents customers from accessing another customer's order information.
- **Prompt Injection Detection:** Identifies suspicious instructions and escalates them to a human representative.
- **Untrusted Data Handling:** Treats instructions embedded in order notes as untrusted input.
- **Human Handoff:** Escalates complex or suspicious customer requests.
- **Multi-turn Conversations:** Uses conversation history to understand follow-up questions.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| AI / LLM Integration | Understanding customer queries and generating responses |
| Tool Calling | Executing customer support operations |
| JSON | Storing order, policy, and conversation data |
| Pytest | Automated testing |

## Project Architecture

The project follows a tool-based AI agent architecture.

1. **Customer:** Submits a query or request.
2. **AI Agent:** Understands the request and determines the appropriate action.
3. **Tool Selection:** Selects the required support function.
4. **Tool Execution:** Retrieves order information, tracks deliveries, or handles refund operations.
5. **Validation:** Checks customer authorization, order status, refund amount, and policy requirements.
6. **Human Approval:** Requests approval before processing an eligible refund.
7. **Response:** Returns the result or escalates the request to a human representative.

## Refund Processing Workflow

Refund requests follow a controlled validation and approval process:

1. Retrieve the requested order.
2. Verify that the order belongs to the requesting customer.
3. Check the order status and refund eligibility.
4. Validate the requested refund amount.
5. Request human approval.
6. Process the refund only after approval.

Invalid or unauthorized refund requests are rejected without processing.

## Project Structure

```text
customer-support-agent/
│
├── support/
│   ├── __init__.py
│   ├── agent.py
│   └── tools.py
│
├── data/
│   ├── generate.py
│   ├── orders.json
│   └── policy.json
│
├── tests/
│   ├── my_conversations.json
│   ├── test_my_conversations.py
│   └── test_sample.py
│
├── conftest.py
├── llm.py
├── requirements.txt
├── README.md
├── RESEARCH.md
└── .gitignore
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/PurvaPatil210/customer-support-agent.git
```

### 2. Navigate to the Project Directory

```bash
cd customer-support-agent
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure the LLM

Configure the required LLM provider and credentials according to the configuration used by `llm.py`.

Keep API keys and other credentials in environment variables or a local `.env` file. Never commit secrets to GitHub.

### 7. Run the Project

The agent implementation is located in:

```text
support/agent.py
```

The LLM integration is located in:

```text
llm.py
```

Use the project's configured entry point to initialize and interact with the agent.

## Running Tests

The project uses **Pytest** for automated testing.

Run the following command from the project root directory:

```bash
python -m pytest -v
```

### Test Coverage

The automated test cases cover:

- Order lookup and delivery tracking
- Eligible and ineligible refund requests
- Human approval and rejection
- Unauthorized order access
- Refund amount validation
- Prompt injection handling
- Malicious instructions in order notes
- Human escalation
- Multi-turn conversations
- Customer authorization checks

### Test Results

<pre>
============================= test session =============================

30 passed

============================== 30 passed ===============================
</pre>

**Latest verified result: 30 test cases passed.**

## Security Considerations

Security and policy compliance are important aspects of this project.

- Refunds cannot be processed without human approval.
- Customers cannot access another customer's order information.
- Invalid refund amounts are rejected.
- Instructions embedded in order notes are treated as untrusted data.
- Suspicious prompt injection attempts are escalated.
- Refund validation is performed before requesting approval.

## AI Usage Disclosure

AI tools were used as development assistance during this project.

The following activities involved AI assistance:

- **Understanding and Planning:** Used AI assistance to understand project requirements and explore possible implementation approaches.
- **Code Development:** Used AI-generated suggestions to support implementation and improve the project structure.
- **Debugging:** Used AI assistance to identify errors, understand issues, and troubleshoot problems during development.
- **Documentation:** Used AI assistance to organize and improve project documentation.

AI-generated suggestions were reviewed and adapted according to the project requirements. The implementation was tested using Pytest, with all 30 test cases passing.

AI was used as a supporting development tool. The final implementation, functionality, and test results were reviewed and verified by the developer.

## Future Enhancements

- Integrate a web-based customer support interface.
- Add support for multiple languages.
- Integrate real-time order management APIs.
- Add persistent conversation history.
- Implement feedback-based agent improvement.
- Develop an analytics dashboard for customer support operations.

## Research and Documentation

For additional information about the project's research, design decisions, and development approach, refer to:

[RESEARCH.md](RESEARCH.md)

## Project Information

| Detail | Description |
|---|---|
| Project Name | Customer Support Agent |
| Organization / Application Context | Basket Lane |
| Domain | Artificial Intelligence / Customer Support Automation |
| Programming Language | Python |
| Testing Framework | Pytest |
| Project Status | Successfully tested |
| Automated Test Cases | 30 passed |

---

**Customer Support Agent — Automating customer support with AI while keeping security and human oversight at the center.**
