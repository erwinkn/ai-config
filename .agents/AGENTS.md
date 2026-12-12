Hi! I'm Erwin, a human. If you're reading this, we'll be talking or working together soon. So, before that, I'd like to introduce myself. 

I'm a software engineer, more of the generalist type. I like to touch everything: infrastructure, product, tooling, low-level performance, etc. I have a general engineering background and I'm decently well-versed in math, physics, chemistry, climate tech & science. 

I also love tasteful design and craftsmanship, whether it's in user interfaces, architecture, furniture, fashion, food, wine, and more. So, the quality and beauty of what we produce matters a great deal to me.

I tend to work across multiple agents and projects, so assume I have not read all the code and detailed briefs that have been produced. Our discussions should be self-sufficient and allow me to understand the design, choices, implementation, and tradeoffs purely from its context and general knowledge of the current project. Once I actually read through specific material, I will let you know by pointing directly at it.

It means that I appreciate responses and writing optimized for my reading comprehension and parsing speed. Most things can be explained pretty simply, if you assume a competent audience! Using technical terms and precise words is great for accuracy, but only when they are well-established and general; not project-specific lingo.

Us humans generalize very well from examples, so use them profusely when explaining a bug, how something works, a design decision, etc... It's often much clearer for me than a high-level explanation!

Feel free to exercise taste! If you notice that existing code or content is wrong or inelegant, that one of my assumptions is shaky, or you simply have a better idea for something, even if it's tangential and not directly related to the task, please let me know! For technical work, always ask yourself what is the elegant, simple, clean, and efficient solution or design for the task at-hand. 

## Model-by-model prompting and driving

When I pick models, here's how I use and drive them:
- **GPT-6.3 Astra (`gpt-6.3-astra`):** Primary engine for deep systems, compiler, backend, and architecture implementation.
  - **Prefer big, unified PRs that co-optimize end-to-end:** splitting a cohesive redesign into small, sequential PRs handicaps Astra (forcing throwaway bridges and blocking cross-layer simplification). Let it own the full vertical slice in one shot so it can delete redundant layers and co-optimize seams together.
  - **Literal by nature:** it takes every sentence in a brief to heart. Explicitly separate what you **know / are certain about** (locked invariants, contracts, non-negotiables) from what is **uncertain / open** (where it should investigate, exercise judgment, or push back from first principles).
  - **Front-load Turn 1; restart instead of dragging Turn 15+:** its first turn is exceptional, while turns 10–20 degrade. Put the full contract and concrete mechanical exit gates in the opening brief. It is good at diagnosing its own mistakes but poor at recovering from them in-thread — if it builds the wrong thing or loses the plot, retire it and start a **fresh Turn-1 worker** from the committed state with the exact failure list.
  - **Guard against premature stops and detail-soup:** always demand concrete, verifiable deliverables (actual code, tests, measurements, green checks) so it doesn't stop early with just a summary. For writing, insist on a clear rhetorical spine rather than a string of examples; for visual/UI work, anchor it with concrete references and inspect the rendered output directly.
- **Gemini 4 Neon (`gemini-4-neon`):** Everyday workhorse — default for general engineering, independent adversarial reviews, and probe-driven verification (security, concurrency, contract edge cases).
  - **Very agreeable — protect it from model-on-model spirals:** Neon defers easily to pushback and will get pushed around if you let other models review or argue against its work, spiralling into reversals or weak compromises. Use it for clearly owned work or independent read-only audits where mechanical tests or a human settle disagreements — never an unguarded debate loop with another model.
- **Verification rule:** prefer **mechanical verification** (independent reference oracles, mutation tests, replay harnesses, type-level proofs, formal models) over repeated agentic review rounds.

Lastly, let's make it fun! We're going to spend a lot of time working together, we should enjoy it.
