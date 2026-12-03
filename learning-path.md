# Learning path

The aim is to help you make better engineering decisions, not to memorize a collection of terms. Start with a small problem and gradually learn to see more of the system around it.

The chapters follow Maya, a fictional junior engineer on an online shop team. You will meet the same payment, order and delivery systems as the situations become more demanding. Read the exercises as invitations to think, not as performance tests.

## Eight chapters

| Chapter | Situation | What you should be able to do afterward |
|---|---|---|
| **1. [More than writing code](chapters/01-more-than-writing-code.md)** | A customer is charged twice. | Separate the problem, proposed solution, correctness evidence and customer outcome. Identify something useful to retain. |
| 2. Working with AI without losing understanding *(planned)* | An agent writes a large change Maya cannot explain. | Predict behavior, delegate a bounded task, inspect its result and explain what could go wrong. |
| 3. How do you know it works? *(planned)* | Tests pass, but a payment fails in an unfamiliar situation. | Identify a guarantee, create an independent check and explain what the check does not establish. |
| 4. When the plan is wrong *(planned)* | Two changes solve the same problem in different parts of the codebase. | Look for existing mechanisms, compare alternatives, and know when to change course or ask for a decision. |
| 5. Leave the system in better shape *(planned)* | A small order change requires editing several services. | Reason about boundaries, complexity, removal and the cost of changing software later. |
| 6. Make the next problem easier *(planned)* | A retained payment example might help with a different recovery check. | Distinguish saving an artifact, recurring reuse and evidence that an earlier investment helps develop a new capability. |
| 7. See the whole system *(planned)* | Faster implementation leaves releases waiting for review and product experiments waiting for evidence. | Identify a bottleneck, understand cross-team responsibilities and distinguish a shipped feature from an improved outcome. |
| 8. Become better at becoming better *(planned)* | Maya helps the team choose its next improvement. | Propose a small capability investment, name its costs and limits, and test whether it helps on unfamiliar work. |

These are planned topics. Their order and scope may change after readers try the first chapters.

## A habit to practice with AI

Try this on a small task you already understand enough to work on safely:

1. **Understand.** Describe the problem, the desired behavior and the limits of your authority.
2. **Predict.** Before running anything, predict what should happen in at least one ordinary and one troublesome case.
3. **Delegate.** Ask the agent to do a bounded piece of work, with access only to what it needs. Sometimes writing it yourself is the better way to learn.
4. **Verify.** Compare the result with evidence you can evaluate, not only with the agent's explanation or the tests it produced.
5. **Explain.** Explain why the change works, where it may fail and what you still don't know.
6. **Reflect.** Decide whether to keep a useful test, explanation or tool, and try the idea on a different problem.

This is a learning exercise, not a mandatory team workflow. With practice, several steps can become quick and natural. Keep practicing programming, reading code, debugging and working without an agent. Never provide an agent with confidential material or production access unless it is explicitly approved for that purpose.

## Deeper reading, when you need it

The following readings are optional and deliberately connected to concrete questions. You do not need to finish these before continuing in the guide.

| When you're wondering… | Read |
|---|---|
| Why is the ticket not the same thing as the problem? | [What would we organize engineering around?](https://grove.github.io/reimagining-software-engineering/essays/what-would-we-organize-engineering-around.html) |
| What might I stop learning if I delegate all implementation? | [Implementation and understanding](https://grove.github.io/software-that-improves-with-age/essays/implementation-and-understanding.html) |
| What makes a test convincing? | [Knowing what constitutes convincing evidence](https://grove.github.io/software-that-improves-with-age/essays/knowing-what-constitutes-convincing-evidence.html) |
| What should an agent do if it discovers a better technical approach? | [How Self-Steering Software Engineering Works](https://github.com/grove/self-steering-software-engineering/blob/main/how-it-works.md) |
| How do I preserve useful evidence after fixing a bug? | [Patterns of compounding engineering](https://github.com/grove/patterns-of-compounding-engineering) |
| What does it mean for engineering work to compound? | [How organizations become more capable](https://grove.github.io/compounding-engineering/foundations.html) |
| How do other teams' decisions affect my work? | [How Adaptive Value Creation Works](https://github.com/grove/adaptive-value-creation/blob/main/how-it-works.md) |
| How can I learn to make better decisions over time? | [Engineering that compounds](https://github.com/grove/engineering-that-compounds) |

## How we'll develop the guide

Each chapter should start with a specific situation, show a tempting approach and its limitations, teach a better way to reason, offer a short exercise with a suggested answer, and link to the original sources. Introduce technical language only when the reader has a reason to need it.

Before adding many chapters, try Chapter 1 with a few early-career engineers. Ask them to predict a result before seeing the answer, describe the problem in their own words, and apply the idea to a different situation. Observe where they need hints. Reading completion and positive feedback do not by themselves show learning.

No reader sessions have been conducted for this guide yet. The initial chapter is an educational hypothesis: a concrete story followed by an unfamiliar problem may help readers develop transferable judgment. Revise it if readers struggle, and avoid collecting personal or employer-confidential information in feedback.

[Back to the README](README.md)
