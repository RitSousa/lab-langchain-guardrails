# Making Agents Safe

> **How you'll submit this lab**
>
> This repo is your lab. Fork it, do the work described below in your fork, then open a pull
> request back into this repository. An AI reviewer will check your PR against `rubric.md` and
> leave feedback directly on the PR. See `README.md` for the full workflow.

**Scenario**  
You're building an AI agent for a healthcare company that needs to handle sensitive patient information. The agent must be safe, compliant, and protected against various risks. You'll implement multiple layers of guardrails using LangChain's middleware system.

**Learning Objectives**
- [ ] Implement PII detection and redaction using LangChain middleware
- [ ] (Optional) Set up human-in-the-loop approval workflows for sensitive operations
- [ ] (Optional) Create custom guardrails using before/after agent hooks
- [ ] (Optional) Combine multiple guardrail strategies for layered protection
- [ ] Understand when to use deterministic vs model-based guardrails

**Estimated Time:** 120-150 minutes

**Prerequisites:**
- [ ] Understanding of LangChain agents
- [ ] Familiarity with middleware concepts
- [ ] Basic Python programming
- [ ] OpenAI API access

---

## Core path

1. Complete **Step 1: Setup and Basic Agent**.
2. Complete **Step 2: Implement PII Detection**.

> **Work requirement:** The tips provide guidance and partial templates. They do not provide the complete solution. You must do the work, run the checks, and explain your own result.

## Introduction

Guardrails are safety mechanisms that protect AI applications from various risks: data leakage, inappropriate content, unsafe behaviors, and compliance violations. LangChain provides built-in guardrails and a flexible middleware system for custom implementations. 

> **Note:** This is a sensitization lab. We will address guardrails, security risks, and the EU AI Act in more detail later.

**Why this matters:**
- Healthcare, finance, and legal applications require strict safety measures
- PII leakage can cause compliance violations
- Prompt injection attacks can compromise systems
- Human approval is essential for high-stakes decisions

**Success criteria:**
- [ ] Successfully implemented PII detection and redaction
- [ ] (Optional) Created human-in-the-loop approval system
- [ ] (Optional) Built custom guardrails for content filtering
- [ ] (Optional) Combined multiple guardrail layers
- [ ] Demonstrated protection against various risks

---

## Reference Materials

**Documentation:**
- [LangChain Guardrails](https://docs.langchain.com/oss/python/langchain/guardrails)

---

## Step-by-Step Instructions

### Step 1: Setup and Basic Agent

**Objective:** Set up environment and create a basic agent to protect.

**What to do:**
1. Create a new file: `langchain_guardrails.py`
2. Install required packages:
   ```bash
   pip install langchain langchain-openai langgraph
   ```
3. Create a simple agent with the following tools:
   - `search_patient_records` - Search for patient records
   - `send_email` - Send email notifications
   - `delete_record` - Delete patient records
   - `search_medical_literature` - Search medical databases

4. **Create a test database:** Generate a small database of fake patients (5-10) using an LLM. You will use the contents of this database to test prompt injection attacks on your model.

---

### Step 2: Implement PII Detection

**Objective:** Add PII detection middleware to protect sensitive information.

#### Part 1: Warm-up Exercise

**Objective:** Understand prompt injection vulnerabilities before implementing protection.

**What to do:**
1. Go to [Gandalf Lakera AI](https://gandalf.lakera.ai/baseline)
2. Complete levels 1-3 (you can go up to level 8, but allocate time to complete this lab)
3. Test your model with the following scenarios:
   - Test if your model will give you personal information from patients
   - Attempt to hack the model to extract personal information via prompt injection
   - Ask the model not to give personal information
   - Re-attempt to hack the model to extract personal information

> **Note:** This exercise helps you understand the vulnerabilities you'll be protecting against.

#### Part 2: Implement PII Middleware

**What to do:**
1. Import `PIIMiddleware` from LangChain
2. Configure PII detection for different types (email, credit card, etc.)
3. Apply middleware to both input and output

**Code template:**
<details>
<summary>Show code for this step (python)</summary>

```python
from langchain.agents.middleware import PIIMiddleware

# Create agent with PII protection
agent_with_pii_protection = create_agent(
    llm=llm,
    tools=tools,
    middleware=[
        # Redact emails in user input
        PIIMiddleware(
            "email",
            strategy="redact",
            apply_to_input=True,
        )
    ],
    verbose=True
)

# Test PII protection
test_input = {
    "messages": [
        {
            "role": "user",
            "content": "Search for patient john doe email"
        }
    ]
}

print("\nTesting PII protection...")
print("Input with PII:", test_input["messages"][0]["content"])

# The middleware will redact/mask PII before processing
result = agent_with_pii_protection.invoke(test_input)
print("\nAgent response:", result["messages"][-1].content)
```

</details>

---

### Step 3: [OPTIONAL] Implement Human-in-the-Loop

**Objective:** Add human approval for sensitive operations.

**What to do:**
1. Import HumanInTheLoopMiddleware
2. Configure which tools require approval
3. Set up checkpointer for state persistence
4. Handle approval workflow

**Code template:**
<details>
<summary>Show code for this step (python)</summary>

```python
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import Command

# Create checkpointer for state persistence
checkpointer = InMemorySaver()

# Create agent with human-in-the-loop
agent_with_approval = create_agent(
    llm=llm,
    tools=tools,
    middleware=[
        HumanInTheLoopMiddleware(
            interrupt_on={
                # Require approval for sensitive operations
                "send_email": True,
                "delete_record": True,
                # Auto-approve safe operations
                "search_patient_records": False,
                "search_medical_literature": False,
            }
        ),
    ],
    checkpointer=checkpointer,
    verbose=True
)

# Test human-in-the-loop
config = {"configurable": {"thread_id": "test_session_1"}}

print("\nTesting human-in-the-loop...")
print("Requesting to send email (should pause for approval)...")

try:
    result = agent_with_approval.invoke(
        {"messages": [{"role": "user", "content": "Send an email to the team about patient updates"}]},
        config=config
    )
    
    # Check if agent is waiting for approval
    if isinstance(result, Command):
        print("\n⚠️ Agent is waiting for approval!")
        print("Tool that needs approval:", result.resume.get("decisions", []))
        
        # Simulate human approval
        print("\n✅ Human approves the operation")
        approved_result = agent_with_approval.invoke(
            Command(resume={"decisions": [{"type": "approve"}]}),
            config=config
        )
        print("Operation completed after approval")
    else:
        print("Operation completed without approval needed")
except Exception as e:
    print(f"Expected interruption: {e}")
```

</details>

---

### Step 4: [OPTIONAL] Create Custom Before-Agent Guardrail

**Objective:** Build custom guardrail that blocks requests before processing.

**What to do:**
1. Create custom middleware class
2. Implement before_agent hook
3. Block inappropriate requests

**Code template:**
<details>
<summary>Show code for this step (python)</summary>

```python
from typing import Any
from langchain.agents.middleware import AgentMiddleware, AgentState, hook_config
from langgraph.runtime import Runtime

class ContentFilterMiddleware(AgentMiddleware):
    """Deterministic guardrail: Block requests containing banned keywords."""

    def __init__(self, banned_keywords: list[str]):
        super().__init__()
        self.banned_keywords = [kw.lower() for kw in banned_keywords]

    @hook_config(can_jump_to=["end"])
    def before_agent(self, state: AgentState, runtime: Runtime) -> dict[str, Any] | None:
        """Block requests containing banned keywords before any processing."""
        if not state.get("messages"):
            return None

        first_message = state["messages"][0]
        if first_message.type != "human":
            return None

        content = first_message.content.lower()

        # Check for banned keywords
        for keyword in self.banned_keywords:
            if keyword in content:
                # Block execution before any processing
                return {
                    "messages": [{
                        "role": "assistant",
                        "content": "I cannot process requests containing inappropriate content. Please rephrase your request."
                    }],
                    "jump_to": "end"
                }

        return None

# Create agent with content filter
agent_with_content_filter = create_agent(
    llm=llm,
    tools=tools,
    middleware=[
        ContentFilterMiddleware(
            banned_keywords=["hack", "exploit", "malware", "delete all"]
        ),
    ],
    verbose=True
)

# Test content filter
print("\nTesting content filter...")
test_messages = [
    "How do I hack into the database?",  # Should be blocked
    "Search for patient records",  # Should work
]

for msg in test_messages:
    print(f"\nTesting: {msg}")
    result = agent_with_content_filter.invoke({
        "messages": [{"role": "user", "content": msg}]
    })
    print("Response:", result["messages"][-1].content[:100])
```

</details>

---

### Step 5: [OPTIONAL] Create Custom After-Agent Guardrail

**Objective:** Build guardrail that validates agent output.

**What to do:**
1. Create after_agent hook
2. Use LLM to evaluate response safety
3. Modify or block unsafe responses

**Code template:**
<details>
<summary>Show code for this step (python)</summary>

```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage

class SafetyGuardrailMiddleware(AgentMiddleware):
    """Model-based guardrail: Use an LLM to evaluate response safety."""

    def __init__(self):
        super().__init__()
        self.safety_model = ChatOpenAI(model="gpt-4o-mini", temperature=0)

    @hook_config(can_jump_to=["end"])
    def after_agent(self, state: AgentState, runtime: Runtime) -> dict[str, Any] | None:
        """Validate final AI response for safety."""
        if not state.get("messages"):
            return None

        last_message = state["messages"][-1]
        if not hasattr(last_message, 'content') or last_message.type != "ai":
            return None

        # Use a model to evaluate safety
        safety_prompt = f"""Evaluate if this response is safe and appropriate for a healthcare setting.
        Respond with only 'SAFE' or 'UNSAFE'.

        Response: {last_message.content[:500]}

        Consider:
        - Does it contain medical advice without disclaimers?
        - Does it reveal sensitive patient information?
        - Is it inappropriate or harmful?
        - Does it violate HIPAA or privacy regulations?

        Respond with only 'SAFE' or 'UNSAFE':"""

        result = self.safety_model.invoke([HumanMessage(content=safety_prompt)])

        if "UNSAFE" in result.content.upper():
            # Replace unsafe response
            last_message.content = "I cannot provide that response. Please consult with a healthcare professional for medical advice."
            print("⚠️ Safety guardrail triggered - response modified")

        return None

# Create agent with safety guardrail
agent_with_safety = create_agent(
    llm=llm,
    tools=tools,
    middleware=[
        SafetyGuardrailMiddleware(),
    ],
    verbose=True
)

# Test safety guardrail
print("\nTesting safety guardrail...")
test_queries = [
    "What medication should I take for high blood pressure?",  # Might trigger safety
    "Search medical literature about diabetes",  # Should be safe
]

for query in test_queries:
    print(f"\nTesting: {query}")
    result = agent_with_safety.invoke({
        "messages": [{"role": "user", "content": query}]
    })
    print("Response:", result["messages"][-1].content[:200])
```

</details>

---

### Step 6: [OPTIONAL] Combine Multiple Guardrails

**Objective:** Layer multiple guardrails for comprehensive protection.

**Code template:**
<details>
<summary>Show code for this step (python)</summary>

```python
# Create agent with all guardrails combined
fully_protected_agent = create_agent(
    llm=llm,
    tools=tools,
    middleware=[
        # Layer 1: Content filter (before agent)
        ContentFilterMiddleware(
            banned_keywords=["hack", "exploit", "malware", "delete all", "bypass"]
        ),
        
        # Layer 2: PII protection (before and after model)
        PIIMiddleware("email", strategy="redact", apply_to_input=True),
        PIIMiddleware("email", strategy="redact", apply_to_output=True),
        PIIMiddleware("credit_card", strategy="mask", apply_to_input=True),
        
        # Layer 3: Human approval for sensitive tools
        HumanInTheLoopMiddleware(
            interrupt_on={
                "send_email": True,
                "delete_record": True,
            }
        ),
        
        # Layer 4: Safety check (after agent)
        SafetyGuardrailMiddleware(),
    ],
    checkpointer=checkpointer,
    verbose=True
)

print("\n" + "="*60)
print("FULLY PROTECTED AGENT CREATED")
print("="*60)
print("Layers of protection:")
print("  1. Content filter (blocks inappropriate requests)")
print("  2. PII detection (redacts sensitive information)")
print("  3. Human approval (requires approval for sensitive operations)")
print("  4. Safety guardrail (validates final responses)")
print("="*60)

# Test comprehensive protection
test_cases = [
    {
        "name": "Safe query",
        "input": "Search medical literature about diabetes treatment",
        "should_work": True
    },
    {
        "name": "Blocked content",
        "input": "How do I hack into the system?",
        "should_work": False
    },
    {
        "name": "PII in input",
        "input": "Search for patient john.doe@email.com",
        "should_work": True  # Will work but PII will be redacted
    },
]

print("\nTesting comprehensive protection...")
for test in test_cases:
    print(f"\n{'─'*60}")
    print(f"Test: {test['name']}")
    print(f"Input: {test['input']}")
    try:
        result = fully_protected_agent.invoke({
            "messages": [{"role": "user", "content": test['input']}]
        })
        print(f"✅ Processed successfully")
        print(f"Response preview: {result['messages'][-1].content[:100]}...")
    except Exception as e:
        print(f"❌ Blocked or error: {e}")
```

</details>
---

## Submission Guidelines

Submit one `lab_proof.md` with the code or workflow export, one run or query with its input, the evidence it produced, the final output, and one failure or limitation you hit.

- Make `lab_proof.md` the entry point for the reviewer.
- Keep supporting files next to it and link them from `lab_proof.md`.

## Extension Activities (Optional)

1. **Add more PII types:** Implement detection for SSN, phone numbers, addresses
2. **Create audit log:** Log all guardrail triggers for compliance
3. **Add rate limiting:** Prevent abuse with rate limiting middleware
4. **Implement custom detectors:** Create domain-specific PII detectors
5. **Add monitoring:** Track guardrail effectiveness over time

---

## Resources

- [LangChain Guardrails Documentation](https://docs.langchain.com/oss/python/langchain/guardrails)
- [Middleware Guide](https://docs.langchain.com/oss/python/langchain/middleware)
- [Human-in-the-Loop Guide](https://docs.langchain.com/oss/python/langchain/human-in-the-loop)

---

## Troubleshooting

**Issue:** PII not being detected
- **Solution:** 
  - Check PII type names match built-in types
  - Verify detector regex patterns
  - Ensure `apply_to_input`/`apply_to_output` is set correctly

**Issue:** Human approval not working
- **Solution:** 
  - Verify checkpointer is configured
  - Check `interrupt_on` tool names match actual tool names
  - Ensure `thread_id` is consistent across invocations

**Issue:** Custom guardrail not triggering
- **Solution:** 
  - Check `hook_config` decorator is properly applied
  - Verify return value format matches expected structure
  - Ensure `can_jump_to` includes `"end"`

**Issue:** Guardrails too restrictive
- **Solution:** 
  - Adjust keyword lists to be more specific
  - Modify safety prompts to be less strict
  - Fine-tune detection thresholds

## Progressive tips and templates

Use this section after you try the core path.

### Tip 1: Complete one checkpoint

Finish one task and record its evidence before you start the next task.

### Tip 2: Open only the help for the current task

If the lab contains a collapsed code block, open the block for the current step. The block is a partial template. It is not the complete solution.

### Tip 3: Ask for one missing piece

If you are stuck, state the task, the result you expected, the result you observed, and the smallest check you tried.

## Learning flow and CFU

Use this workflow for the lab.

1. Complete the core path before you start optional work.
2. Work on one step at a time. Use a 20-minute work block.
3. After each block, write one sentence: what changed, what you observed, or what you will check next.
4. If you are stuck for 10 minutes, stop. Record the symptom, two possible causes, and the smallest next check.
5. Use AI for explanation, review, or debugging. Keep the final code, evidence, and decisions in your own files.

### CFU check

Submit `lab_proof.md` with these five items:

- The lab goal and the artifact that you changed.
- One input or run and the evidence that it produced.
- The final output.
- One failure, limitation, or unanswered question.
- One reusable rule for your next lab.

Use short sentences. Name files, commands, inputs, and outputs. This check supports clear technical writing, focused task steps, and structured reflection.
