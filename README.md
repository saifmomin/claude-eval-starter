# Getting Started with Claude Evals

**UNDERSTAND → BUILD → SCALE**

How do you know whether your Claude solution actually works?

This practical starter guide helps you define evaluation tasks, test Claude's responses, inspect failures, and decide what to improve. Start with a simple evaluation, then explore techniques for evaluating tool-using agents.

## Get Started

| Step | Resource | What You'll Learn |
|---|---|---|
| 1. UNDERSTAND | [Eval Starter Guide](eval-starter-guide.md) | Understand Input, Expected, Actual, Score, and graders |
| 2. BUILD | [Basic Eval: Support Ticket Triage](basic-claude-eval-bedrock.ipynb) | Run your first eval using a deterministic Python grader |
| 3. SCALE | [Advanced Eval: Order Support Agent](advanced-claude-eval-bedrock.ipynb) | Evaluate agent outcomes, tool calls, and safety boundaries |

Both notebooks use **Claude Haiku 4.5 through Amazon Bedrock**.

## What You'll Practice

- Define evaluation tasks with clear success criteria.
- Compare Claude's Actual results against Expected results.
- Build and run deterministic Python graders.
- Inspect PASS/FAIL results and investigate failures.
- Evaluate agent outcomes, tool-use behavior, and defined safety checks.
- Understand when to introduce repeated trials, regression testing, and more advanced evaluation techniques.

## Run the Examples

**Prerequisites**
- Python 3.10+
- VS Code with the Jupyter extension
- Python packages: `boto3` and `ipykernel`
- Configured AWS credentials
- Amazon Bedrock access to Claude Haiku 4.5

**Steps**

1. Clone or download this repository.
2. Open either notebook in VS Code.
3. Select your Python kernel.
4. Run the cells sequentially, starting with Step 1.
5. Review the evaluation results and final decision.

Install the required packages if needed:

    pip install boto3 ipykernel

**Note:** Running the notebooks makes live, billable Amazon Bedrock calls. Both examples use synthetic data and do not connect to production business systems.

## Important

These are **learning exercises**, not production-ready solutions.

Passing a small evaluation suite does not establish production reliability. Real-world use requires representative test cases, repeated trials, and additional checks appropriate to the solution's risks.
