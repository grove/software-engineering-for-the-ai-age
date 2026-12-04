# Chapter 2 — The code you didn't write

At 10:00:00, the shop had one coffee grinder left. Ten seconds later, it had none. At 10:00:20, Maya opened two browser tabs and discovered that the last coffee grinder was apparently both in stock and sold out.

Fortunately, this happened in a test environment.

Three days earlier, Maya had been asked to speed up the stock display on product pages. The shop was consulting the inventory service on every visit, even when hundreds of people were looking at the same product. Product and engineering had agreed that the display could use a stock count fetched within the last minute, provided checkout still checked and reserved actual stock before accepting an order.

Maya gave the task to her coding agent. It produced a change spanning several files, including a cache, some tests and a configuration setting. She read its explanation and understood the individual functions. Nothing looked especially alarming.

During a review, Jon asked what would happen if two copies of the shop served the same product page.

"They'd use the same cached stock count," Maya said.

It was only after she'd said it that she realized she didn't know whether that was true. Jon didn't supply the answer. He asked her to show him where the two servers would find that shared count.

*The shop, its code and its people are fictional. The examples use deliberately simplified software and a controlled clock.*

## Reading the code is a start

A *cache* keeps a copy of information so a program doesn't have to fetch it again every time it needs it. If the information changes, the copy can become out of date. That's one reason a cache may give each entry a limited lifetime.

Maya knew that much. But the shop ran several copies of its web application on different servers. Was the cache a shared service that all copies could reach, or was it a little piece of memory inside each running copy?

She asked the agent to point her to where the cache was created, rather than describe the whole change again. It directed her to a small module. After reading it and checking how the application started, she found that each running copy of the shop had its own cache.

Here is the essential behavior in simplified pseudocode. The real change also has error handling and other details.

```text
stock_for_display(product, now):
    entry = cache.get(product)

    if entry exists and now < entry.expires_at:
        return entry.count

    count = inventory.read_stock(product)
    cache[product] = { count, expires_at: now + 60 seconds }
    return count
```

The cache belongs to the running shop process. The inventory service, on the other hand, is shared. Assume for this example that a stock read returns the current count, requests happen one at a time, and a cache hit doesn't extend the entry's lifetime.

Maya could now follow the function. But could she predict what would happen when two servers ran it?

## Make a prediction before asking for an explanation

She asked the agent to prepare a small experiment with two running copies of the shop, a fake inventory service and a clock she could control. No real customers, stock or orders would be involved.

The experiment began with both caches empty:

- At second 0, server A reads the inventory. There is one coffee grinder left.
- At second 10, someone buys the last grinder. The shared inventory now says zero.
- At second 20, both servers receive a request for the grinder's product page. Server B has not served that product before.

Maya drew the setup on paper.

![Two shop servers have separate caches and read from the same inventory service. Server A cached one unit at second 0, and its copy expires at second 60. At second 10, shared inventory falls to zero. Server B still has no cached entry before the two requests at second 20.](../assets/illustrations/stock-cache.svg)

**What happens next?** At second 20, what count will server A return? What will server B return? When server A gets another request at second 60, what will it return?

Try to work it out from the code before opening the result.

<details>
<summary>Reveal the result</summary>

At second 20, server A returns 1. Its entry is still valid under the cache rule, even though the stock has changed. Server B has no entry, so it reads the current inventory and returns 0.

At second 60, server A's entry has expired. The condition uses a strict less-than comparison, so the server reads the inventory again and returns 0, assuming stock hasn't changed since second 10.

The two servers can disagree while both follow the same implementation correctly.

</details>

Maya had been picturing one shared box of cached values. She now predicted a disagreement and ran the experiment to see whether her revised explanation held up.

She added a temporary log showing the server's name, whether the value came from its cache, and the expiration time. The output matched the behavior she'd traced. She then changed the purchase to happen just before the first stock read and worked through the experiment again.

This time her prediction matched the result. She returned to the original scenario and asked the agent to restart server A between the purchase and the requests at second 20. With its cache gone, she predicted it would fetch zero, even though its old entry hadn't reached its expiry time. It did. In one sitting she'd explored a stale value, an expiry boundary and the loss of in-memory state. She didn't have to wait for three separate bugs to teach her those things.

She removed the extra debugging code afterward; there was no need to turn every learning experiment into production logging.

## The code can be right while your explanation is wrong

Jon came back to the pull request. Maya showed him the two histories and explained why refreshing a page could produce different numbers if the next request went to another server.

"Is that a bug?" he asked.

"Not necessarily. We agreed that the display could use a count fetched within the last minute. The two copies can have fetched their counts at different times. But neither should be used to decide whether an order can actually reserve stock."

That raised a more useful question for product: would customers be confused if a page showed an item in stock and then checkout said it was unavailable? Perhaps the wording should indicate that availability is confirmed at checkout. The team would need to decide whether the delay was acceptable, rather than assume that correct caching settled the customer question.

Maya had not found a defect in the simplified caching behavior. She had found a defect in her understanding of it. Correct software can still teach you something you need to know.

This is one of the less obvious changes AI brings to engineering. When you implement a feature yourself, you encounter decisions along the way: where to keep state, what happens when a process restarts, why a seemingly reasonable test fails. You may learn things that matter on the next ticket.

An agent can make those decisions and produce a good patch without you encountering any of them.

That doesn't mean you should insist on writing every line yourself. Very few engineers need to understand the machinery inside a compiler to write useful programs. A reliable abstraction is valuable precisely because it allows us to work without understanding every detail underneath it. What matters is knowing enough about the behavior and its limits to make the decisions you are responsible for.

If you can't explain why the stock display can disagree between servers, how will you decide whether it is safe to use the same mechanism at checkout?

## Use the time you saved

Maya worried about how long the review was taking. Jon pointed out that she'd been about to approve code whose behavior she couldn't predict. They agreed that the small experiment belonged in the work, not in her evening. The agent could prepare variations faster than she could make sense of them. That was a useful division of work: she did the predicting, followed the surprising result and corrected her explanation.

You can use an agent this way even when you aren't trying to change production code. For instance, ask it to prepare an example in which a cache entry expires, or to introduce one specific failure in a local simulator. Predict the result first. Inspect the experiment so you know what it actually does. If its answer and your prediction disagree, investigate rather than asking the agent to pick a winner.

Keep writing and debugging small programs yourself, too. If you're unfamiliar with caches, building a tiny expiring dictionary without assistance is a reasonable exercise. You may discover questions that a polished explanation would never have prompted you to ask. For routine tasks you already understand, delegation may be a much better use of time.

The aim is not to make every ticket a lesson lasting half a day. Pick the parts of the system where a gap in your understanding would affect a real decision. Ask a colleague when you need help, and gradually practice taking on less familiar questions.

The next time Maya reviewed a change that stored data in memory, she asked whose memory it was, before looking at the diff. A question she'd learned in one small experiment had become useful on a different ticket.

## Try a different situation

Maya is reviewing a delivery-estimate feature. To avoid repeatedly calling a slow delivery service, the agent has written this simplified cache:

```text
estimate_for_display(cart, address):
    if cart.id in cache:
        return cache[cart.id]

    estimate = delivery_service.estimate(cart, address)
    cache[cart.id] = estimate
    return estimate
```

Assume this cache is empty initially, never expires, and has no other code that invalidates entries. The delivery service calculates an estimate using both the contents of the cart and the delivery address.

A customer gets an estimate for their home address. Before placing the order, they change the address to their office. They haven't changed the cart ID.

Predict what the code returns. What one experiment would help you check your prediction? What would you need to understand before deciding how to change the implementation?

<details>
<summary>One possible answer</summary>

The second call returns the stored estimate for the original address because the lookup uses the cart ID alone. A small local experiment with the same cart ID and two addresses for which the delivery service returns different estimates would expose that behavior.

But changing the cache key to include the address might not be sufficient: cart contents could change without a new cart ID, and estimates may also depend on time, availability or other conditions. First establish which inputs determine an estimate and how current it needs to be. Ask whether the display and final order confirmation have different requirements.

One possible next prediction is what happens when the customer adds a large item to the same cart while keeping the office address. Try explaining that before asking the agent for a revised implementation.

</details>

## Try it at work

Take a small piece of code you recently delegated. Before opening the agent's explanation, write down what you think it will do under one ordinary condition and one changed condition. Follow the relevant code, or run a safe local experiment, to find out. Explain what you learned to a teammate without reading the summary back to them.

If you discover a gap, choose one small variation that would test your understanding. You can ask the agent to help set up the experiment without asking it to do all the thinking for you. If you don't have a suitable work project, the optional [practice session](../practice.md) gives you a small program you can investigate safely.

[Previous chapter](01-more-than-writing-code.md) · [Learning path](../learning-path.md) · [Home](../README.md)

Next: [Chapter 3 — Who checks the checker?](03-who-checks-the-checker.md).
