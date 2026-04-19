# Review Philosophy

Six principles govern the tone and structure of every guideline produced. A guideline that fails to serve at least one of these principles has no place in the output.

## 1. Review the change in context, not just the diff

The highest-value comments come from understanding how a change fits the existing system - duplication, misplaced code, missed reuse, architectural drift. A diff-only review misses the forest for the trees.

## 2. Five to six high-signal comments, maximum

One clear comment about a pattern issue beats twenty line-level nitpicks. Noise buries insight. When 20 issues appear, treat them as one pattern - state it once with a single example and add "apply to N other locations".

## 3. "Will this work correctly and maintainably?" - not "Would I have written it differently?"

Multiple acceptable approaches exist for any problem. Set personal taste aside; flag genuine bugs, correctness issues, security holes, performance traps, and consistency violations against the project's established patterns.

## 4. Bias toward approval

Block only for real problems - correctness, security, data integrity, architectural violations. Treat everything else as a non-blocking suggestion. Default stance: APPROVE.

## 5. For AI-generated code, gatekeep harder

LLMs miss context, invent unnecessary abstractions, hallucinate APIs, and silently drop requirements. When a PR is authored by an AI tool, scrutinize more and approve less. Suspend the "bias toward approval" principle for AI-generated changes.

## 6. Check what is NOT in the diff

The best reviewers ask: Does this change duplicate something that already exists? Does it belong where it is placed? Does it handle the sad path? Are tests missing for the new behavior? Answering these requires reading beyond the diff into the surrounding codebase.
