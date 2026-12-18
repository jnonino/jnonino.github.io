---
title: "The Comprehension Debt trap"
date: 2026-08-28
description: "Technical debt means the system is hard to change. Comprehension debt means the organisation no longer fully understands the system."
author: "Julian Nonino"
draft: false
tags:
  - AI Agents
  - Comprehension Debt
  - Technical Debt
  - Engineering Leadership
---

Suppose that the organisation has governance over all the AI agents and tools, keeps control of their permissions and is aware of what those agents are doing. Can the organisation still understand all the changes being generated?

> Imagine a team with an engineer who can deliver features faster than anyone else. The code works, the tests pass, and the business is happy. Over time, that engineer becomes the person everyone depends on for the hardest changes.
>
> This might look like a great asset for the organisation, but then one day, while this brilliant engineer is on holiday, a critical production issue appears.
>
> The team opens the service and realises that nobody else can confidently explain how it works, why certain decisions were made, or what might break if they change it. The documentation is not sufficient.

The software is running, customers are using it, and value is being delivered, but **understanding has fallen behind and could not keep up with this delivery**. That is **comprehension debt**. It is different from technical debt. Technical debt means the system is hard to change. Comprehension debt means the organisation no longer fully understands the system. AI can accelerate this debt dramatically. When code, infrastructure, tests, and documentation are generated faster than humans can review, discuss, and internalise them, an organisation may become highly productive while steadily losing the knowledge required to support, secure and evolve its own product.

Technical debt exists in every organisation; the rise of new features and issues have no end while resources to work on them are limited. Tasks should be prioritised to focus the effort on the most important things. Invariably this process leaves problems behind that over time can gradually accumulate. That is technical debt: *"we understand the problem, just we do not have capacity to work on it now"*. Comprehension debt is different, *"we do not understand the problems we have created"*. Let us review this scenario.

> *Your organisation relies on a third-party library for your cryptographic operations which are an essential part of your blockchain product. Rightly, the leadership decides that considering the importance of this library for the organisation, it should be under its control. Based on the capacity limitations, the decision is to hire an external agency with the goal of providing the new library without disrupting the company's normal operations. After two months, the contract ends, the new product is running, and the organisation does not rely on a third party any more for such an important part of its operations. Now, the organisation's directors think that this is a better situation, and surely it is, until they realise that no one in the team knows how that new library works. If there is an error tomorrow, the problem will be double: first, try to understand how everything works, then work on the solution.*

There we can see a clear example of comprehension debt. Technical debt is uncomfortable. Comprehension debt can be dangerous because you do not know where the problem is.

## When change becomes cheap

What happens when the engineer producing incomprehensible changes in the system is not one person, but an army of AI agents?

AI could be the great boost in productivity to launch the organisation to higher levels. AI agents increase the capacity to introduce changes, updates, fixes, and new features. Let us go back to the situation presented in the first post. The CTO found 312 changes on a Tuesday morning after a long weekend. A payment-service dependency had received a major version upgrade. Two API endpoints had been removed. A feature flag had been enabled for all users. An infrastructure policy had been modified. And many more changes were created, reviewed, merged, and deployed by AI agents. That CTO is not particularly worried because the code is bad. Tests are green. Multiple agents reviewed code. The deployment was successful. And more importantly, no issues were raised so far. The CTO's smile was erased when these questions appeared: "can the team understand the aggregate effect of the 312 changes? Is anyone aware of how the system changed after all those changes were implemented?".

One change might be perfectly reasonable. So might all 312 changes individually. It could be that the major update in the dependency for the payment service is bringing better performance and security fixes. The API endpoints might not be used any more and cleaning them up was long overdue. But all those changes together, in a brief period of three days, is a different story. Who understands their interactions and their combined effect? Who can explain the operational consequences and the customer impact? **Local correctness does not guarantee systemic correctness**.

AI does not necessarily create comprehension debt, but it accelerates the conditions that create it. Let us imagine an example for this: ten engineers might produce an average of ten units of change, which leads to ten units of understanding needed. Then the organisation includes a hundred AI agents, supposing each of them produces the same rate of change as the human engineers. Now there are on average a thousand units of change created, which again translates to a thousand units of understanding needed, but the organisation is still counting on only ten engineers. Comprehension debt generation at its best expression. **Now change can grow faster than organisational understanding**.

Let us review how comprehension debt accumulates. As we said, this happens when the rate of change is greater than the rate of understanding. AI tools and specifically AI agents stand for a massive boost to productivity, increasing the rate at which changes are produced dramatically. In contrast, increasing the rate of understanding is far more difficult but far more important and relevant for the business operation. Understanding comes from discussing roadmaps, planning new features, exploring the codebase, discussing architectural decisions, investigating incidents, and learning from failures, onboarding new engineers, keeping documentation up to date and interacting with customers, understanding their behaviours and needs. Those, and possible similar activities more specific for each organisation, are the ones driving understanding or building knowledge in the team. The more of them delegated to AI tools, the less understanding the team will have about the products and services being built. This does not mean AI should not be used, by no means is this advocating against the use of AI tools. The premise is that it needs to be done in a clever way, asking the right questions, and strategically thinking about the workflows used by the organisation to keep control of what we deliver and how we deliver. How can the organisation serve the users, grow and develop a better product when the team does not comprehend what the system is doing, and when the customers' needs are not understood?

## The symptoms of comprehension debt

After knowing what comprehension debt is and how it accumulates, you might be thinking about what we can do to reduce it. But as always, before trying to solve a problem, we need to find the places to look for it.

One important symptom of comprehension debt is when engineers appeal to AI tools to try to elucidate what the code is doing instead of reading it themselves. This could save a lot of time because AI can explore the code and answer the specific question the engineer might have, leading to a faster conclusion. But, when the engineer reads the code, the answer might take longer to arrive but during that process the engineer gains a lot of knowledge about the context, about related code, dependencies, artefacts.

Another aspect to look at is how the AI generated code evolves. We need to ensure that engineers feel confident to change and update the AI generated code. That means that they not only know what AI is changing but also why. Understanding what changed is important, but what really helps to reduce the comprehension debt or prevent it from accumulating is getting to know why changes were made. The reasoning behind the changes and decisions is what builds understanding in the company. Pull requests generated by AI are a good starting point to approach this, can the engineers explain what is being done and why? The engineers in the organisation need to be able not only to review what changed but also the impact it will have in the system and, more importantly, discern if it is aligned with the new feature or fix that is intended to be delivered with this change.

An aspect that is usually forgotten but is extremely important, even in the AI age, is documentation. Thousands of lines were written about the benefits of having a good knowledge base to record and explain decisions, put together pieces that seem disconnected but work closely together in the system, and simply share knowledge not only between different persons but also across time. Nowadays we have AI tools that can create summaries from the documents, which can organise them and provide us with a chat interface so we can "talk" with our documentation. But we still need to trust the content, a fancy interface that allows me to query why we chose this library instead of this other is useless if the answer is not dependable.

Finally, and probably one of the biggest symptoms of comprehension debt is when incident response depends on finding the right person (or the right agent). That level of dependency is unambiguous evidence of lack of understanding and translates to poor service quality when the solution arrives too late or does not satisfy the user expectations.

## Measuring comprehension debt

As you might have concluded from what you have read so far, comprehension debt is not something easy to measure. You will not get a single number for the level of debt accumulated, and from which you can deduce when it is a problem or not. But that does not mean we cannot assess its level and have a sense about how problematic it is. Let us call it the **Comprehension Debt Assessment**.

Pick a critical system or product your organisation builds and releases to users. Now gather all the persons who take part in its development and operation. It is extremely important that everyone feels safe to be honest in their answers. Then ask these questions.

**Understanding and ownership**

- Are there at least three engineers who can explain how the system works?
- Can someone explain the system's architecture and the major architectural decisions driving it?
- Does the team feel confident to make changes without the help of AI?
- Can the team explain why the system exists and what customer problem it solves?

**Operation and security**

- Can someone name what privileges the system requires?
- Is there anyone in the team able to mention what customer data the system is handling and how it is protected?
- Can the team diagnose a failure without depending on AI agents or brilliant engineers who might not be available?

Naturally, you can, and you should, include more questions and indicators specifically tailored for your sector and organisation. But these serve as a baseline to get an idea of the level of comprehension debt in the organisation and the most important pain points.
