# Editorial guide

Write for a colleague who knows a little programming and wants to become a good engineer. Assume curiosity and intelligence, not prior familiarity with the vocabulary of software architecture, research or organizational design.

This is a book people should want to read. It is also technical nonfiction: fictional situations must teach real concepts accurately. The original seven repositories are the sources of the deeper arguments. Our job is to make those arguments approachable without flattening the important distinctions or promoting untested ideas as facts.

## Give each chapter a reason to exist

Before drafting, write down one insight the reader should still be able to use a week later. Choose a situation where that insight changes a decision. If a second concept needs a long explanation, consider saving it for another chapter.

For most chapters, aim for 1,000–1,500 words of main reading, with exercises and optional reading outside that range. This is a guide to pacing, not a quota. A shorter chapter that teaches its idea well is preferable to a longer one padded to a target.

Begin with a problem, a puzzling result or a choice. Let the reader see why the idea matters before naming it. Explain unfamiliar words when they become useful. A reader who has not heard the term *idempotency* should be able to understand the behavior before learning its name.

## Tell the story honestly

Maya is a junior engineer, not an empty vessel waiting for a senior engineer to deliver a lecture. She can be impatient, observant, resourceful, mistaken or right. Let her investigate, make predictions and sometimes disagree. Her colleagues have jobs to do and constraints of their own. Good engineering is rarely a scene in which everyone agrees on a perfect answer.

The shop and its people are fictional. Don't invent real customer outcomes, incidents, measurements or the author's experience. Keep the fiction technically plausible. If an example omits an important real-world complication, explain the boundary briefly or link to a deeper treatment. Never let the story imply that a payment or security change is ready for production simply because a demonstration passes.

Use humor sparingly. A dry observation about a confusing log message or a surprising bug is welcome. A joke at a junior engineer's expense is not. Avoid sitcom dialogue, exaggerated villains, forced punchlines and a senior character who always has a clever answer.

## Write like a thoughtful engineer

| Cut or revise | Prefer |
|---|---|
| A generic claim that AI is changing everything | The particular decision that becomes harder or easier in this example |
| A sequence of rhetorical questions with no answers | One good question followed by an investigation |
| A slogan restating the previous paragraph | A consequence, counterexample or useful distinction |
| Elaborate names for ordinary practices | A familiar word, with a technical term introduced when it helps |
| Lists and headings on every screen | Prose with a natural rhythm; headings at real changes of subject |
| Overconfident explanations or a tidy universal rule | The evidence, its limits and a case where a different answer is better |
| Empty encouragement or fake intimacy | Respect for the reader's time and ability to think |

Do not polish away the details that make the situation interesting. Vary sentence and paragraph length naturally. Use contractions where they sound normal. Avoid strings of emphatic fragments, excessive boldface, motivational endings, formulaic contrasts and restating the chapter's thesis at every turn. A precise contrast can be useful; repetition is not.

An especially useful test for generated prose: could this paragraph be inserted into almost any article about AI and software engineering? If it could, either give it a concrete job in this chapter or delete it. Read the remaining prose aloud. If a colleague wouldn't plausibly say it, rewrite it.

## Illustrate the idea, not the page

Use a diagram when spatial relationships, timing, quantities or competing alternatives are difficult to follow in prose. Prefer simple, legible illustrations over decorative graphics. A small example, a table or a sentence is sometimes better.

Store chapter-specific SVGs in `assets/illustrations/`, with a descriptive filename. Use the same restrained palette and clear labels as the payment-timeout illustration: dark ink, warm neutral backgrounds, a muted green for successful actions and rust for an interruption or risk. Color should reinforce meaning, never carry it on its own. Keep text large enough to read on a narrow screen; stack panels if that helps. Give each image meaningful alternative text in Markdown and an accessible title and description in SVG. Essential information should also be understandable from the surrounding text.

Occasional comic panels are welcome when the visual contrast carries a teaching point. Do not make illustrations a mandatory count per chapter.

## Invite the reader to think

Use these devices when they fit, not as a rigid template:

- **What happens next?** Ask for a prediction before revealing the result. A prediction is more useful than guessing a term.
- **Spot the problem.** Offer a small flawed change, claim or test the reader can examine.
- **Something worth remembering.** End a difficult explanation with a useful, specific insight, without repeating it throughout the chapter.
- **Try it at work.** Suggest one bounded question or action that fits ordinary engineering work and respects team authority.
- **Down the rabbit hole.** Link a small number of relevant original articles for a reader who wants more depth.

Exercises should have an approachable starting point and give the reader a chance to think before displaying a possible answer. GitHub's collapsible details blocks work for this. A transfer exercise should change something consequential about the situation, rather than simply ask the reader to apply the same recipe to a renamed object. Accept alternative answers that identify assumptions and support their reasoning.

## Check accuracy and learning, not just polish

A chapter is ready for review when:

- The story has a credible problem, decision and consequence; its central insight can be stated plainly.
- The opening makes a reader want to find out what happens. Unfamiliar terms are explained at the point of need, and the text is short enough for the idea.
- Technical claims have been checked against appropriate source material; limits of examples, fictional data and research hypotheses are visible. Link original work rather than silently reproducing it.
- The main exercise can be attempted with the knowledge in the chapter, and its suggested answer actually addresses the question.
- Illustrations have descriptive alternatives, labels are readable, relative links resolve and the chapter can be read without any particular AI tool.
- A separate editorial pass has removed generic filler, repeated conclusions, implausibly neat dialogue and unnecessary terminology.

When possible, ask someone in the target audience to read it. Observe where they pause or need explanations. Ask them to explain the decision in their own words and apply the idea to a different problem. Ask whether they wanted to keep reading and what they would cut. Do not lead them toward the preferred answer.

No reader tests have yet been conducted for this book. A good editorial review is not evidence that the teaching works. Revise the chapter when reader behavior suggests that it does not.

[Learning path](learning-path.md) · [Home](README.md)
