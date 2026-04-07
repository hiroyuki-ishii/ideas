
# Intervenability as a Comparative Axis for Humans, LLMs, and Software

Most comparisons between humans and AI focus on capability.
This note argues that the more fundamental difference is intervenability.

A recurring question in AI is whether large language models (LLMs) will eventually “converge” to human intelligence. Some argue that with sufficient scale, model behavior will approximate human responses. Others insist that LLMs are fundamentally different—mere statistical machines with no real understanding.

Both positions miss something important. They compare systems at the level of outputs, while ignoring a deeper structural dimension.

> **The key difference between humans, LLMs, and conventional software is not capability, but intervenability—how accessible their internal state is to external modification.**

---

## A Shared Abstraction

We can describe all three systems—humans, LLMs, and traditional software—within a common framework: a decision process with an internal (latent) state.

- **Humans**: memory, emotion, bodily signals, and social context  
- **LLMs**: weights, context windows, and system prompts  
- **Software**: explicit, structured, tightly constrained state  

At this level, the systems are comparable. Each maps inputs to outputs through an evolving internal configuration.

The key difference lies in how that state can be accessed and modified.

---

## Intervenability as a Comparative Axis

| System     | Latent State Richness | Intervenability |
|------------|----------------------|----------------|
| Human      | High                 | Low            |
| LLM        | High                 | High           |
| Software   | Low / Structured     | N/A (via reimplementation) |

Human internal states are rich but difficult to access or control directly. Education, experience, and pharmacology influence them slowly, indirectly, and often irreversibly.

LLMs expose unusually direct control interfaces. Prompts, context engineering, and fine-tuning enable rapid, targeted intervention.

Traditional software is reliable but rigid. Its state is explicit, but it does not support flexible, high-dimensional reasoning—and thus does not exhibit the same class of failures.

---

## A Different Answer to “Convergence”

From this perspective, the question “Do LLMs converge to humans?” becomes ill-posed.

Even if outputs become similar, the systems differ fundamentally in how their internal states are governed.

An LLM with human-level inaccessibility would cease to function as an LLM. Prompting and alignment would break.

Conversely, increasing access to human internal states (e.g., via neurotechnology or BCI) would move humans toward LLM-like intervenability.

Rather than converging, these systems occupy different regions in a shared design space.

---

## Collapse and Reversibility

LLMs exhibit **diversity collapse**: reasoning trajectories lose diversity under pressure, leading to systematic errors.

Humans exhibit loosely analogous phenomena (cognitive rigidity, perseveration, reduced option diversity), but these are often less reversible.

LLMs, in contrast, allow intervention:
- reset context
- modify prompts
- restructure reasoning

Traditional software does not collapse in this sense—it fails through rigidity, not dynamic degradation.

This places LLMs in an intermediate regime:  
complex enough to fail like humans, but accessible enough to steer.

---

## Why Intervenability Matters

This intermediate regime creates a new class of systems where:

- failures can emerge dynamically (like humans), but  
- mitigation can be applied externally and structurally  

> **Intervenability turns some cognitive failures into engineering problems.**

This reframes AI system design:

- What parts of internal state are accessible?
- At what timescales can we intervene?
- Which failures are reversible?

---

## Conclusion

Humans, LLMs, and conventional software can be understood within a shared abstraction of systems with internal state.

But they differ sharply along one crucial axis:

> **how easily that state can be accessed and modified.**

This difference shapes capability, failure modes, and controllability.

The future of AI may depend less on matching human intelligence, and more on how safely we can intervene in the processes that produce it.