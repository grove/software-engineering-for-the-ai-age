# Chapter 3 — Who checks the checker?

Maya had just broken the shop's delivery-price calculation on purpose.

Every customer would now get free delivery. It didn't matter how much they spent. They could order a teaspoon and have it delivered for nothing.

She ran the tests for the new calculation.

They passed.

"That's going to be a popular bug," said Jon, looking over her shoulder.

Maya had been reviewing a change to the shop's free-delivery policy. The rule was simple enough that she could work out the expected price on a piece of paper. That made what she had just seen particularly annoying.

*The shop and its policies are fictional. The calculations in this chapter use whole-dollar amounts for simplicity.*

## The case of the missing five dollars

The shop used to offer free standard delivery when customers spent at least $50 on merchandise, before applying any discount. Product had changed the rule: the $50 threshold should now apply **after** discounts. Standard delivery below that threshold would still cost $5.

For this example, ignore taxes, other delivery options and unusual products. Assume the merchandise subtotal and discount are nonnegative whole-dollar amounts, and the discount cannot exceed the subtotal.

Maya asked her coding agent to implement the new rule and test it. When she reviewed the result, she noticed a familiar-looking helper function:

```text
qualifies_for_free_delivery(subtotal, discount):
    return subtotal >= 50

delivery_fee(subtotal, discount):
    if qualifies_for_free_delivery(subtotal, discount):
        return 0
    return 5
```

It had forgotten the discount. The agent had retained the old rule in the helper function.

A customer with $50 of merchandise and a $10 discount would pay $40 for the items. Under the new policy, their delivery should cost $5. The proposed code would give it away.

So why had the tests passed?

Maya found this check, simplified here:

```text
test_delivery_fee():
    subtotal = 50
    discount = 10

    expected = 0 if qualifies_for_free_delivery(subtotal, discount) else 5

    assert delivery_fee(subtotal, discount) == expected
```

An assertion checks that a condition is true. If it isn't, the test fails.

**Spot the problem.** What value does this test expect? What value does the implementation return? Will the test notice that the discount has been ignored?

<details>
<summary>Reveal the answer</summary>

Both values are 0. The test uses the very same function that contains the mistake to decide what the delivery fee should be. It checks that the delivery function uses the helper's answer consistently, but it does not check whether the helper's answer is right.

</details>

![The first check obtains both the actual and expected fee from the same incorrect eligibility rule, so 0 equals 0 and the test passes. The second uses the agreed policy independently to obtain an expected fee of 5; the incorrect actual fee of 0 fails the comparison.](../assets/illustrations/checking-delivery.svg)

A test needs a source for its expected result. If that source is the code being tested, agreement may tell you much less than you think.

There can be good reasons to test whether a function uses another function correctly. But such a test cannot establish that the other function implements the business rule. Maya needed a different kind of check.

## Work out the answer somewhere else

Maya closed the code and opened the product decision that described the new policy. She drew a few examples on a sticky note.

| Merchandise | Discount | After discount | Expected delivery fee |
|---:|---:|---:|---:|
| $50 | $10 | $40 | $5 |
| $49 | $0 | $49 | $5 |
| $60 | $10 | $50 | $0 |
| $70 | $10 | $60 | $0 |

Jon asked whether a customer spending exactly $50 after a discount should receive free delivery. Maya pointed to the words *at least* in the agreed rule.

She turned those examples into tests. This time, each test compared the returned price with a number worked out from the policy, not a number obtained from the production helper.

```text
assert delivery_fee(50, 10) == 5
assert delivery_fee(49, 0)  == 5
assert delivery_fee(60, 10) == 0
assert delivery_fee(70, 10) == 0
```

The first assertion failed. The implementation returned 0 instead of 5.

This was progress. Maya had a check that could distinguish the old policy from the new one. The test wasn't particularly clever, and it didn't require much code.

This is one form of *independent verification*: the expected behavior comes from something other than the implementation you're trying to assess. Here, the source is an agreed policy and a calculation simple enough to do by hand. In other situations you might use a trusted reference calculation, a reviewed business example or records from another system.

Independent doesn't necessarily mean that a different person must write the test. Asking a second agent to work from the policy without seeing the implementation can help, for example, but two agents can misunderstand the same sentence. You still need to know why the expected answer is justified.

Maya asked the agent to fix the rule while keeping her new tests unchanged.

## Can the tests catch a real mistake?

Before accepting the new implementation, Maya made two temporary changes in a separate local copy. The first told the eligibility function to always return true; the second told it to always return false. Neither belonged anywhere near the real shop.

That first experiment was the one that had made Jon laugh. The original circular test passed, even though everyone would get free delivery. With the independently worked examples, the cases below $50 failed. When Maya tried always charging for delivery instead, the cases at and above $50 failed.

She asked the agent for another plausible fault that the checks might miss. It suggested changing `>=` to `>`. Maya worked out which example ought to fail before letting it try the change: the discounted total of exactly $50. The check failed for the predicted reason.

There is a name for this technique: *mutation testing*. You introduce a small, deliberate fault and see whether the tests catch it. Tools can generate many such changes, but you can learn a lot from a few carefully chosen ones.

The useful question isn't simply whether a test fails. It is whether it fails for the reason you expected. A missing dependency or a syntax error tells you nothing about whether a check catches an incorrect delivery charge. Maya inspected the actual mismatches before undoing her temporary changes.

Notice why both free-delivery and paid-delivery cases matter. A test that only checks that the fee is never negative would happily accept a function that always returns zero. That rule may be worth checking, but it cannot establish the whole policy.

Maya now had evidence about three plausible mistakes: ignoring discounts, giving everybody the same fee, and getting the threshold wrong. She didn't have evidence about international delivery, taxes or interactions with other discounts. Those were outside the example and needed their own treatment if the change could affect them.

## What would convince you?

There is a temptation to treat an impressive number of tests as evidence of an impressive level of correctness. AI makes it particularly easy to generate long test files, complete with reassuring names.

Instead of beginning a review by counting tests, pick a guarantee the change needs to preserve. Ask where the expected result comes from and which plausible mistake the test would reject.

In Chapter 1, Maya kept two histories from the payment simulator. Those histories were useful because they described a real distinction the code needed to handle: a lost request versus a lost reply. But even a beautifully written simulator can leave out something the actual provider does. A test of the simulator cannot settle every question about the real payment service.

For important integrations, you may also need to check against the provider's documented contract and approved test environment. For a rewrite, running the old and new implementations on the same inputs can reveal surprising differences. It doesn't tell you which version is right: in today's example, the old price would deliberately differ under the new policy. Nor do two matching answers rule out a mistake they share.

How much evidence you need depends on what happens if you are wrong. A change to a display label and a change to the payment ledger deserve different scrutiny. You need to understand what the change can affect before you decide how much to investigate.

Maya's little table could not establish whether the new policy was a good business decision, either. That would require observing actual outcomes after an appropriate release, not writing another arithmetic test.

Before finishing the review, Maya put the little policy table next to the tests. It was a common point of reference for engineering and product, rather than a claim hidden in the current implementation. When somebody proposed another delivery policy, an agent could produce a candidate in a local checkout and compare it with the reviewed examples before anyone committed to the change. They would still have to agree which expectations the new policy ought to change.

## Try a different situation

The shop has another simple rule: a refund must never exceed the amount a customer paid, and it should equal the amount requested when that amount is within the limit.

Assume that the paid and requested amounts are nonnegative whole-dollar values. For this exercise, there are no earlier refunds, fees or partial settlements.

An agent produces a test that runs the refund calculation with a thousand combinations of amounts and checks only this property:

```text
0 <= refund(paid, requested) <= paid
```

Can you think of an obviously wrong implementation that passes every one of these checks? What independently worked examples would you add? How could you tell whether your improved tests catch the mistake?

<details>
<summary>One possible answer</summary>

A function that always returns zero passes the stated check for every valid input. A function that always refunds the entire amount paid passes it too.

Work out a few answers directly from the refund policy:

| Paid | Requested | Expected refund |
|---:|---:|---:|
| $40 | $15 | $15 |
| $40 | $60 | $40 |
| $40 | $0 | $0 |
| $40 | $40 | $40 |

The first example rejects both constant behaviors. The excess-request case checks the limit, the zero-request case checks that no refund is owed, and the exact-limit case checks the boundary.

Try the deliberately incorrect functions in an isolated local calculation and check that the added assertions fail for the relevant amount. Then restore the correct candidate. You could also check that the refund never exceeds the amount requested. That extra property is useful, but alone it would still accept always returning zero.

No money needs to move in this exercise. A real refund service would have additional requirements, such as accounting for prior refunds, authorization and interrupted operations.

</details>

## Try it at work

Choose one test for a change you're reviewing. Read its expected result before reading the implementation. Work out what justifies that result and name a realistic mistake it should catch. If it is safe and permitted to do so, try that mistake in a disposable local copy and see whether the test notices.

You may discover that the existing check is perfectly useful. If it isn't, you've found a precise reason to improve it.

[Previous chapter](02-the-code-you-didnt-write.md) · [Learning path](../learning-path.md) · [Home](../README.md)

Next: [Chapter 4 — The feature we didn't build](04-the-feature-we-didnt-build.md).
