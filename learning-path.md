# Learning path

Start with a bug and gradually learn to see more of the system around it. First work out what a change should achieve, then learn to judge the code and the evidence. Later, discover how better understanding can improve the software itself, how earlier work can help a team develop new abilities, and how those abilities can change what the shop can do for its customers. Those are connected opportunities, not automatic consequences of using AI.

The chapters follow Maya, a fictional junior engineer on an online shop team. You will meet the same payment, order and delivery systems as the situations become more demanding. Read the exercises as invitations to think, not as performance tests.

## Eight chapters

| Chapter | Situation | One idea worth taking away |
|---|---|---|
| **1. [The bug that passed every test](chapters/01-more-than-writing-code.md)** | An apparently sensible fix for a duplicate payment breaks another part of the payment flow. | The ticket may already contain a guess at the solution. Find the problem behind it. |
| **2. [The code you didn't write](chapters/02-the-code-you-didnt-write.md)** | Two shop servers show different stock counts after Maya delegates a feature. | Delegating implementation doesn't give you understanding. Practice prediction, inspection and explanation. |
| **3. [Who checks the checker?](chapters/03-who-checks-the-checker.md)** | A test accepts a delivery fee calculated from the wrong rule. | A useful check can tell the difference between correct and incorrect behavior. |
| **4. [The feature we didn't build](chapters/04-the-feature-we-didnt-build.md)** | A working pickup-reminder service duplicates the shop's existing delivery machinery. | A good engineer can change a technical plan and design boundaries that make future delegation safer. |
| **5. [Why deleting code can be progress](chapters/05-why-deleting-code-can-be-progress.md)** | An apparently obsolete export still serves a monthly finance import. | Simpler, replaceable implementations can lower the cost of change when the obligations that matter survive. |
| **6. [The bug that kept paying us back](chapters/06-the-bug-that-kept-paying-us-back.md)** | Saved timeout histories help the team build a support tool, then an incident reveals what its dashboard missed. | Earlier work may make a distinct capability cheaper or better to develop; examine what was reused, what had to change and what it cost. |
| **7. [Everyone is busy. Why is nothing moving?](chapters/07-everyone-is-busy.md)** | The shop's pickup improvements compete for evidence; a clearer instruction and a reusable report change the work. | A faster part does not guarantee a faster whole; identify what constrains a useful decision and which dependencies can safely disappear. |
| **8. [The engineer you are becoming](chapters/08-the-engineer-you-are-becoming.md)** | An inventory return and earlier investments let Maya reopen a previously impractical customer request. | Finishing a task and becoming better at future tasks are different achievements. Choose what to practice, what to delegate and what to retain. |

All eight chapters are available.

## A habit to practice with AI

Try this on a small task you already understand enough to work on safely:

1. **Understand.** Describe the problem, the desired behavior and the limits of your authority.
2. **Predict.** Before running anything, predict what should happen in at least one ordinary and one troublesome case.
3. **Delegate.** Ask the agent to do a bounded piece of work, with access only to what it needs. Sometimes writing it yourself is the better way to learn.
4. **Verify.** Compare the result with evidence you can evaluate, not only with the agent's explanation or the tests it produced.
5. **Explain.** Explain why the change works, where it may fail and what you still don't know.
6. **Reflect.** Ask what you now understand or can do, what is worth keeping for the next person, and whether that might help you undertake different, valuable work.

This is a learning exercise, not a mandatory team workflow. With practice, several steps can become quick and natural. Keep practicing programming, reading code, debugging and working without an agent. Never provide an agent with confidential material or production access unless it is explicitly approved for that purpose.

If you don't have a work project to practice on, try the optional [practice session](practice.md). It gives you a small program to predict, check, change and use for a different purpose. You can work on paper or run it locally.

## How we'll develop the guide

The [editorial guide](EDITORIAL.md) is the standard for new chapters. Each chapter should make sense using what the reader has already learned. New ideas need a reason to appear, a clear explanation and an opportunity to put them to use. There is no required external reading.

Try the book with a few early-career engineers before deciding what to expand or revise. Ask them to explain Maya's payment mistake and tackle the shipping exercise, predict the order estimate in Chapter 2, challenge the refund check in Chapter 3, make a justified technical choice in Chapter 4's report-export exercise, evaluate the recovery-tool removal in Chapter 5, assess the proposed carrier evaluation in Chapter 6, investigate the database-migration queue in Chapter 7, and tackle the final workshop challenge in Chapter 8, without hints. Let the reader choose an approach before revealing the suggested answer; assess whether the reasoning integrates customer outcomes, independent evidence, delegation boundaries, recovery and opportunities for future work rather than whether it matches a prescribed design. Observe where they need help and ask what they found interesting, confusing or slow. Give them an unfamiliar scenario before and after reading, with equivalent difficulty but different details. Without naming the book's lessons, ask them to decide what to investigate, what evidence to seek, what to delegate, and what might make a later task possible. Compare their reasoning, not recall of chapter terminology. Include a mentor or independent assessor if available. The [reader review guide](reader-review.md) contains two unfamiliar situations, an observation guide and a short plan for collecting useful feedback. Treat a small reader trial as formative evidence rather than a causal study. Reading completion and positive feedback do not by themselves show learning.

No reader sessions have been conducted for this guide yet. The book is an educational hypothesis: a concrete story followed by an unfamiliar problem may help readers develop transferable judgment. Revise them if readers struggle, and avoid collecting personal or employer-confidential information in feedback.

[Back to the README](README.md)
