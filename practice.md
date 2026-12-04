# Practice: from a working example to a new ability

You can read the book without doing this session. If you don't have a work project or a mentor, use this small fictional example to practice the kinds of decisions Maya makes. Allow roughly 20–30 minutes, or stop after the first part. You can work on paper, run the Python snippets with Python 3, or use a familiar programming language. An AI agent is optional.

You can try part 1 after Chapter 2, part 2 after Chapter 3, and return to part 3 after Chapter 6. Nothing here connects to a real shop. All examples operate on invented data in memory.

## 1. Make your own prediction

A warehouse sends a file of stock adjustments. Each row contains an event identifier, a product and a signed adjustment to its quantity. During this first exercise, every repeat of an event identifier has exactly the same product and adjustment. The same product can have several distinct adjustments.

The job is to summarize the **net adjustments in one file**, counting each event once. The program does not modify stock.

An agent proposes this implementation:

```python
def summarize(rows):
    seen = set()
    totals = {}
    for event_id, product, change in rows:
        if product in seen:
            continue
        seen.add(product)
        totals[product] = totals.get(product, 0) + change
    return totals


rows = [
    ("a", "lamp", 3),
    ("a", "lamp", 3),
    ("b", "lamp", 2),
    ("c", "cable", -1),
]

print(summarize(rows))
```

Before you run it or ask an agent, write down two answers:

- What should the net adjustment for each product be, according to the rule?
- What does this particular program actually return? Trace the first three rows if you are unsure.

If the results differ, explain why. Try changing one condition, such as giving event `b` a different product name, and predict what will happen before running the program again. Restore the original rows before continuing.

<details>
<summary>Compare your prediction</summary>

The expected adjustments are `{"lamp": 5, "cable": -1}`. The program returns `{"lamp": 3, "cable": -1}`. Its set tracks products, so it ignores both the repeated event `a` and the distinct event `b`. It needs to track event identifiers instead.

Changing event `b` to another product such as `"bulb"` would let the incorrect program count it. A test file with only one distinct event per product could therefore miss the problem.

</details>

## 2. Check that your evidence is useful

Write an expected answer for the original rows without asking the program to compute it for you. Add a check for a file containing just a repeated event and another for two distinct adjustments to the same product.

Fix the implementation, or ask an agent to suggest the smallest change. Then see whether your checks reject the original version as well as accept the revised version. If they don't, investigate the checks.

If you use an agent, give it the intended rule and your checks after making your own prediction. Ask it to explain what its change does and which of your tests would catch the old error. Don't treat that explanation as a substitute for tracing the program yourself.

<details>
<summary>One small implementation and set of checks</summary>

Replace the original function with this one, leaving the original version available separately for comparison.

```python
def summarize(rows):
    seen = set()
    totals = {}
    for event_id, product, change in rows:
        if event_id in seen:
            continue
        seen.add(event_id)
        totals[product] = totals.get(product, 0) + change
    return totals


assert summarize(rows) == {"lamp": 5, "cable": -1}
assert summarize([("a", "lamp", 3), ("a", "lamp", 3)]) == {"lamp": 3}
assert summarize([("a", "lamp", 3), ("b", "lamp", 2)]) == {"lamp": 5}
assert summarize([]) == {}
```

The original function should fail the first and third assertions, not the second or fourth. These cases provide evidence about event identity **within one file**. They don't establish that importing several files, recovering after a crash, or applying updates to a real inventory would be safe.

</details>

## 3. Use what you learned on a different question

The warehouse now asks for a preview tool that can tell staff whether a file is ready for a later import. The file might have been assembled incorrectly: the same event identifier could appear with two different adjustments or products.

For this exercise, conflicting uses of an identifier must block the entire file. An exact repeat is still acceptable, but staff want to know how many exact repeats were ignored. The preview must never update stock.

Before implementing anything, decide what the preview should report for these three files:

| File | Rows | Your expected result |
|---|---|---|
| A | `("a", "lamp", 3)`, `("a", "lamp", 3)`, `("b", "lamp", 2)` | ? |
| B | `("a", "lamp", 3)`, `("a", "lamp", 4)` | ? |
| C | `("a", "lamp", 3)`, `("a", "cable", 3)` | ? |

Which parts of your earlier work could help? What did the first program assume that no longer holds?

Try building a preview in a separate function, or ask the agent to propose one. Test whether it rejects both kinds of conflict while still reporting distinct adjustments and exact repeats correctly. You may also choose to reject an empty file if that is the warehouse's agreed policy; don't silently change the policy during implementation.

<details>
<summary>One way to approach the new capability</summary>

File A should be ready, with a lamp adjustment of +5 and one ignored repeat. Files B and C should be blocked: an identifier has been used with conflicting contents. The result must not imply that either conflicting adjustment is safe to import.

The reviewed rows from the earlier work help construct meaningful cases. But the original summary assumes identical contents for repeated identifiers, so its test results are not enough for the preview. A new function could remember the contents associated with each identifier, refuse conflicting files and pass validated rows to the summary.

A small implementation, using the corrected `summarize` from part 2:

```python
def preview(rows):
    rows = list(rows)
    seen = {}
    repeats = 0
    for event_id, product, change in rows:
        payload = (product, change)
        if event_id in seen:
            if seen[event_id] != payload:
                return {"ready": False, "conflict": event_id}
            repeats += 1
        else:
            seen[event_id] = payload
    return {"ready": True, "totals": summarize(rows), "repeats": repeats}


assert preview(rows) == {
    "ready": True, "totals": {"lamp": 5, "cable": -1}, "repeats": 1
}
assert preview([("a", "lamp", 3), ("a", "lamp", 4)]) == {
    "ready": False, "conflict": "a"
}
assert preview([("a", "lamp", 3), ("a", "cable", 3)]) == {
    "ready": False, "conflict": "a"
}
assert preview([]) == {"ready": True, "totals": {}, "repeats": 0}
```

This version reports the first conflict and accepts an empty file as containing no adjustments. It doesn't validate malformed rows, authorization, identifier reuse across files, available stock, or actual import behavior. It does not perform an import.

</details>

## What has changed besides the code?

You have used the same domain examples for two different questions: which adjustments should be counted, and whether a file can be considered ready. The second also needed new expectations and checks. It wouldn't be enough simply to run the old tests again.

If the earlier examples made the second job easier, note what you reused and what you had to learn or change. Did maintaining those examples take effort? Would a fresh implementation have been just as easy? You can't establish compounding from a single informal practice session, but you can start noticing the connection.

If you return to the exercise in a few days, try to explain why the original program was wrong without rereading the answer. Then invent a different situation where two events can affect the same thing but mustn't be treated as the same event.

[Back to Chapter 2](chapters/02-the-code-you-didnt-write.md) · [Learning path](learning-path.md) · [Home](README.md)
