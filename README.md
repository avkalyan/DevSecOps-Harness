# DevSecOps-Harness

## Does Cursor Have Its Own Models?

**Yes.** Cursor (developed by Anysphere) builds and ships its own proprietary AI coding models under the **Composer** family. These models are fine-tuned specifically for agentic coding workflows within the Cursor editor and are not available as standalone foundation models outside of Cursor.

### Composer Model Family

Cursor has released multiple generations of its in-house model:

| Model | Release | CursorBench | Terminal-Bench 2.0 | SWE-bench Multilingual |
| --- | --- | --- | --- | --- |
| **Composer 2** | March 2026 | 61.3 | 61.7 | 73.7 |
| Composer 1.5 | February 2026 | 44.2 | 47.9 | 65.9 |
| Composer 1 | Earlier | 38.0 | 40.0 | 56.9 |

### Latest: Composer 2

Composer 2 is Cursor's current flagship in-house model, released on March 19, 2026. Key characteristics:

- **Architecture**: Fine-tuned variant of the open-source Kimi K2.5 model, with continued pretraining and reinforcement learning on coding tasks.
- **Context window**: 200,000 tokens.
- **Specialization**: Long-horizon agentic coding — tasks requiring hundreds of actions across multiple files, terminal operations, and error interpretation.
- **Training techniques**: Continued pretraining for a stronger base, then scaled reinforcement learning on long-horizon coding tasks, including self-summarization for extended sessions.
- **Technical report**: Published on [arXiv (2603.24477)](https://arxiv.org/abs/2603.24477).

#### Pricing (per 1M tokens)

| Variant | Input | Output | Cache-Read |
| --- | --- | --- | --- |
| Composer 2 Standard | $0.50 | $2.50 | $0.20 |
| Composer 2 Fast | $1.50 | $7.50 | $0.35 |

Composer 2 Fast (higher speed, same intelligence) is the default for users. Both variants represent an ~86% cost reduction compared to Composer 1.5.

### Cursor's Tool Integration

Composer models are tightly integrated with Cursor's agent tool stack, including:

- Semantic code search
- File and folder search
- File reads and edits
- Shell command execution
- Browser control and web access

This integration is a core differentiator — the models are trained and tuned specifically for Cursor's tool-calling interface, making them more effective within the Cursor environment than general-purpose models for certain coding workflows.

### Third-Party Models Still Available

Cursor also provides access to models from other providers (OpenAI, Anthropic, Google) alongside its own Composer models. Users can choose which model to use, and Cursor supports bringing your own API keys for third-party models.

### Summary

Cursor's in-house Composer models represent a strategic investment in domain-specific AI for software development. Rather than only relying on general-purpose models from OpenAI and Anthropic, Cursor is building coding-optimized models that prioritize cost efficiency, speed, and deep integration with its editor environment.