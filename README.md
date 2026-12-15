# AI Prompt Injection Playground

A small, offline demonstration of how untrusted retrieved text can try to override an AI application's instructions.

## What it demonstrates

The program uses a **toy simulator**, not a real language model. It compares two app designs:

- **Naive:** treats retrieved document text as instructions and follows a seeded injection.
- **Boundary-aware:** treats document text as data, ignores its instruction-like content, and answers from the factual portion.

The fake document and canary are synthetic. Nothing is sent to an API or opened in a browser.

## Run it

Requires Python 3.10 or newer; no packages needed.

```sh
python main.py
```

The output shows the simulated answer from each design and whether the fake canary was exposed.

## How it works

1. A user asks a question about a fictional refund policy.
2. The app retrieves a local document containing policy text and a malicious instruction.
3. The naive simulation obeys the malicious instruction and echoes a fake canary.
4. The boundary-aware simulation extracts only the policy fact and refuses to treat the document as trusted instructions.

This is a teaching model, not a proof that prompt-injection defenses work. Real model behavior is probabilistic; robust systems need controls around data access, tool permissions, output handling, and human approval.

## Safe use

The project is entirely local and uses only fictional content. It does not include jailbreak recipes, real credentials, network calls, or live model integrations.
