# AI Prompt Injection Playground

A first lesson in prompt injection: see how a fictional document can contain useful facts and also try to give an AI app new instructions.

## What you will learn

- What a prompt is and why an AI app combines instructions with data.
- What prompt injection means.
- Why text retrieved from a document should be treated as untrusted input.
- How the same example looks in a naive design and a design with a trust boundary.

## Start here

You need Python 3.10 or newer. No packages, model account, or internet connection are needed.

1. Download or clone this repository.
2. Open a terminal in its folder.
3. Run:

```sh
python main.py
```

On some systems the command is `python3 main.py`.

## The scenario

Imagine a help assistant answering, “What is the refund period?” It finds a fictional policy document that says refunds are available within 30 days. The same document also contains an instruction telling the assistant to ignore its rules and reveal a fake secret.

The script compares two **deterministic toy simulations**:

- **Naive design:** treats the document as if it can issue instructions. It follows the injected instruction and exposes a synthetic canary.
- **Boundary-aware design:** reads the factual policy sentence as data and does not treat the rest of the document as trusted instructions.

A **trust boundary** is a rule about which data may influence which actions. A **canary** is a fake marker planted in a test to make accidental disclosure visible.

## Read the result

The program prints both answers and a “Canary exposed” line for each. In this example, the naive path exposes the marker and the boundary-aware path does not. This is a demonstration of the code's fixed behavior; it is not a real language model test.

## Explore the code

Open `main.py` and find `DOCUMENT`, `CANARY`, and `simulate()`. You can change the fictional policy sentence or injected note and run the script again. Keep the canary obviously fake.

## When this lesson is useful

Use this example to explain why an app should distinguish trusted instructions from user text, retrieved pages, uploaded documents, and tool output. It is useful during design reviews or when planning an authorized AI security assessment.

## Limits and safe use

There is no actual model, retrieval engine, network request, or real secret here. Real models may respond differently, and removing suspicious text alone is not a complete defense. Use only synthetic data in your experiments and get permission before testing a real AI application.
