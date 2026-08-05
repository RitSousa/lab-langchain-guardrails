# Making Agents Safe

> **How you'll submit this lab**
>
> This repo is your lab. Fork it, do the work described below in your fork, then open a pull
> request back into this repository. An AI reviewer will check your PR against `rubric.md` and
> leave feedback directly on the PR. See `README.md` for the full workflow.

## Learning Goal

You will build or evaluate one LangChain Guardrails path and prove the answer is grounded in inspectable evidence.

## Working Context

This lab focuses on the chain between source material, tool behavior, and final answer.
You keep the system small enough to trace one query, one retrieval or tool step, and one final output.
The proof should show grounding, not just a successful response.

## Proof of Learning

Submit one `lab_proof.md` with the code or workflow, one query, retrieved or tool evidence, final output, and one failure or limitation.

## Pseudocode

```text
INPUT: source documents, tool result, or user query
DECIDE: retrieval, tool, agent, or guardrail path
BUILD: prepare source -> run path -> capture output
VERIFY: inspect evidence that supports the answer
EXPLAIN: identify one grounding risk or failure mode
```

## Prompt Discipline

Use AI for review, debugging, or critique. Do not ask it to produce the final artifact or final answer.

```text
Role: Retrieval or agent reviewer
Task: Review my plan for grounding and verification.
Inputs: source material, query, tool path, and proof evidence.
Constraints: Do not produce the final answer. Identify weak grounding and missing traces.
Output format: three grounding risks, two trace checks, and one simplification.
Verification: Name the evidence that ties the answer to the source.
```

## Build

## Step-by-Step Instructions

### Step 1: Setup and Basic Agent

Do: Set up environment and create a basic agent to protect.

Do:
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

Do: Add PII detection middleware to protect sensitive information.

#### Part 1: Warm-up Exercise

Do: Understand prompt injection vulnerabilities before implementing protection.

Do:
1. Go to [Gandalf Lakera AI](https://gandalf.lakera.ai/baseline)
2. Complete levels 1-3 (you can go up to level 8, but allocate time to complete this lab)
3. Test your model with the following scenarios:
   - Test if your model will give you personal information from patients
   - Attempt to hack the model to extract personal information via prompt injection
   - Ask the model not to give personal information
   - Re-attempt to hack the model to extract personal information

> **Note:** This exercise helps you understand the vulnerabilities you'll be protecting against.

#### Part 2: Implement PII Detection

Do:
1. Install Microsoft Presidio for PII detection (it's free and open-source):
   ```bash
   pip install presidio-analyzer presidio-anonymizer spacy
   python -m spacy download en_core_web_lg
   ```
2. Use Presidio's `AnalyzerEngine` and `AnonymizerEngine` to detect and redact PII types (email, phone, credit card, etc.) from both input and output strings
3. Wrap your agent's input pre-processing and output post-processing with PII redaction functions

> **Important:** `PIIMiddleware` does not exist in LangChain. Use Presidio or regex-based detection instead (see reference docs above).

---

### Step 3: [OPTIONAL] Implement Human-in-the-Loop

Do: Add human approval for sensitive operations using LangGraph.

> **Important:** `HumanInTheLoopMiddleware` does not exist in LangChain. Human-in-the-loop in modern LangChain is implemented with **LangGraph** using `interrupt_before` or `interrupt_after` in the graph config and an `InMemorySaver` or `SqliteSaver` checkpointer. See the [LangGraph HITL guide](https://langchain-ai.github.io/langgraph/how-tos/human_in_the_loop/).

Do:
1. Rebuild your agent as a LangGraph graph (nodes: agent to tool to agent loop)
2. Configure `interrupt_before=["tools"]` to pause before any tool call
3. Set up a checkpointer (`InMemorySaver`) for state persistence
4. Implement a simple CLI loop that prints the pending tool call, waits for user approval (`y/n`), and resumes or cancels

---

### Step 4: [OPTIONAL] Create a Custom Input Guardrail

Do: Build a function that blocks requests before they reach the agent.

> **Important:** `hook_config` and `can_jump_to` are not real LangChain APIs. Pre/post processing is simply done with Python functions that wrap your agent invocation.

Do:
1. Write a `check_input(user_message: str) -> tuple[bool, str]` function that uses keyword matching or an LLM call to evaluate safety
2. Call this function before passing input to the agent; if it returns `False`, return a rejection message instead
3. Log every blocked request

---

### Step 5: [OPTIONAL] Create a Custom Output Guardrail

Do: Validate agent output before returning it to the user.

Do:
1. Write a `check_output(agent_response: str) -> tuple[bool, str]` function that uses an LLM or keyword list to evaluate response safety
2. Call this function after the agent runs; if it returns `False`, replace the response with a safe fallback message
3. Log every modified response

---

### Step 6: [OPTIONAL] Combine Multiple Guardrails

Do: Layer multiple guardrails for comprehensive protection.
---

## Submission Guidelines


## Extension Activities (Optional)

1. **Add more PII types:** Implement detection for SSN, phone numbers, addresses
2. **Create audit log:** Log all guardrail triggers for compliance
3. **Add rate limiting:** Prevent abuse with rate limiting middleware
4. **Implement custom detectors:** Create domain-specific PII detectors
5. **Add monitoring:** Track guardrail effectiveness over time

---

## Resources

- [LangGraph Human-in-the-Loop](https://langchain-ai.github.io/langgraph/how-tos/human_in_the_loop/)
- [Microsoft Presidio (PII)](https://microsoft.github.io/presidio/)
- [Guardrails AI](https://www.guardrailsai.com/docs)
- [NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)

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

**Issue:** Custom guardrail function not triggering
- **Solution:**
  - Make sure you are calling `check_input()` / `check_output()` explicitly before/after the agent invocation
  - Verify the function returns the expected `(bool, str)` tuple
  - Add a print statement inside the guardrail function to confirm it is being reached

**Issue:** Guardrails too restrictive
- **Solution:**
  - Adjust keyword lists to be more specific
  - Modify safety prompts to be less strict
  - Fine-tune detection thresholds

## Verify

The reviewer can trace one answer back to retrieved content, tool output, or guardrail evidence.

## Explain

Where could the system produce a plausible but unsupported answer?

## Submission Sanity Check

Before you submit:
- Keep only files for this lab.
- Name files clearly.
- Remove secrets, API keys, tokens, and unrelated data.
- Make `lab_proof.md` the entry point for the reviewer.

## Optional Stretch

- Add one targeted improvement: better chunking, reranking, a guardrail, a trace view, or a failure-case test.
- Create a small demo UI with vibecoding only if it helps inspect sources and answers. Deploy only if it can run safely without exposed secrets.
