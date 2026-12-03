# Learning path

The aim is to help you make better engineering decisions, not to memorize a collection of terms. Start with a small problem and gradually learn to see more of the system around it.

The chapters follow Maya, a fictional junior engineer on an online shop team. You will meet the same payment, order and delivery systems as the situations become more demanding. Read the exercises as invitations to think, not as performance tests.

## Eight chapters

| Chapter | Situation | One idea worth taking away |
|---|---|---|
| **1. [The bug that passed every test](chapters/01-more-than-writing-code.md)** | An apparently sensible fix for a duplicate payment breaks another part of the payment flow. | The ticket may already contain a guess at the solution. Find the problem behind it. |
| 2. The code you didn't write *(planned)* | Maya has to explain an agent's large change to a teammate. | Delegating implementation doesn't give you understanding. Practice prediction, inspection and explanation. |
| 3. Who checks the checker? *(planned)* | A test suite accepts a deliberately broken implementation. | Judge evidence by what it can establish and what it could disprove. |
| 4. The feature we didn't build *(planned)* | A proposed feature overlaps with something the shop already has. | A good engineer can change a technical plan when evidence supports a better one. |
| 5. Why deleting code can be progress *(planned)* | A small order change requires editing several services. | The cost of software includes keeping it understandable, dependable and changeable. |
| 6. The bug that kept paying us back *(planned)* | A retained payment example helps with a different recovery investigation. | Reuse is useful; compounding is a further claim about developing a new capability. |
| 7. Everyone is busy. Why is nothing moving? *(planned)* | Faster coding leaves reviews waiting and product experiments competing for attention. | A faster part does not guarantee a faster whole; evidence needs to reach the people who can act. |
| 8. The engineer you are becoming *(planned)* | Maya and her colleagues decide which improvement to invest in next. | Develop your judgment through practice and test whether your investments help with unfamiliar work. |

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

The [editorial guide](EDITORIAL.md) is the standard for new chapters. Give each chapter one central insight, a situation in which it matters, and an opportunity for the reader to discover or apply it. Use technical language when it helps explain something the reader has encountered, not because it appears in the source material.

Before adding many chapters, try Chapter 1 with a few early-career engineers. Ask them to read the chapter without interruption, then explain Maya's mistake and tackle the shipping exercise without hints. Observe where they need help and ask what they found interesting, confusing or slow. Reading completion and positive feedback do not by themselves show learning.

No reader sessions have been conducted for this guide yet. The initial chapter is an educational hypothesis: a concrete story followed by an unfamiliar problem may help readers develop transferable judgment. Revise it if readers struggle, and avoid collecting personal or employer-confidential information in feedback.

[Back to the README](README.md)
