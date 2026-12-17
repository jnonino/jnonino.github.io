---
title: "AI agents are not faster employees"
date: 2026-08-12
description: "AI agents are not accountable for their actions. Then, should they have the same access level as someone who is?"
author: "Julian Nonino"
draft: false
tags:
  - AI Agents
  - DevOps
  - Platform Engineering
  - AI Governance
---

> *Tuesday morning, first day after a long weekend, the CTO opened the dashboard where the status of the company's projects is collected and presented and saw that 312 changes had been merged over the weekend. For a few seconds, he smiled with pride and satisfaction. Six months earlier, the company had begun deploying AI agents across its software delivery pipeline. There were agents configured to implement new features from approved work items. Another agent reviewed pull requests and verified that changes met the organisation's quality standards. More agents were responsible for updating the documentation to keep it in sync with code and feature changes. During the pilot, deployment frequency doubled. Review time collapsed. Customer requests moved through the backlog faster than anyone had thought possible. Now the dashboard looked like a glimpse of the future, the delivery volume in a single weekend was outstanding.*
>
> *Then he opened the list of merged changes. A payment-service dependency had received a major version upgrade. Two API endpoints had been removed. A feature flag had been enabled for all users. An infrastructure policy had been modified. Just to mention some of them. Every change had passed the code review. Every test was green; dozens of tests were updated due to the code updates. That was when he realised that he could not explain why those changes belonged together. The question was no longer if the AI agents could write code. The question was whether the organisation still understood the system it was developing and offering to its customers.*
>
> *Because if one of those 312 changes exposed customer data, caused a production outage, or broke a critical workflow, the incident report would not say: "The AI agents are responsible for this".*
>
> *It would carry the name of the company, the reputation of the company, and ultimately, his own.*

If the scenario described above resonates with you, it could be that you are in an organisation trying to catch the AI wave as many others in the world at this moment. It is likely that you are signing big contracts with AI providers to get access to the latest models and features. Looking to accelerate your delivery. Trying to delegate as much as you can of your workflows to automated agents that can operate at any hour, without rest, without holidays, always available to serve.

But there is one thing you cannot delegate now and probably it will never be possible to do it, **responsibility**. Persons are the core of your organisation. They provide their hard work, their passion, their insights to keep the business running and improve each day. But persons make mistakes. The bright side is that being humans, in most cases, we have feelings, empathy and a reputation to keep. That makes us accountable for our actions. We assume the responsibility when something goes wrong and we try to fix it, again, most of us. We consider how our actions might impact other members of the team we work for, the extended organisation, and customers. AI agents do not work in the same way. They can generate great code, insights, work faster and for longer periods, help you solve problems, but they are not accountable for their actions. Accountability is the key here, no matter how carelessly a person might act, persons can be uniquely identified, and persons can be held accountable. We cannot say the same, at least for now, about AI agents.

Therefore, as long as we rely on human organisations, driven by humans and for humans, AI agents are not accountable for their actions, at least for now. If my bank account details get leaked and I lose my savings or if my hospital gets hacked and my health information gets publicly available online, I am certain that I could not care less if the problem was due to an AI agent making a mistake. In that moment I would like to speak with a real person, not a chatbot. And if the case gets to the court, some real person will have to give the proper explanations, an AI will not assume the responsibility.

## Then, who is accountable?

Nowadays, from the legal point of view, an agent is not accountable for its actions. And that might be correct because most of the time there is a human interacting with the model. But it could be that someday models start actions on their own initiative, and at that point society needs to think about who is going to be accountable in those cases. The question is already being discussed: in 2025 the [Law Commission of England and Wales](https://lawcom.gov.uk/?p=3306) published a discussion paper on AI and the law.

If an agent does something harmful without being asked to, the company behind it should be held accountable. It could be the company that developed the agent, depending on the capabilities it was advertised to have. It could also be the company that deployed it and made it available.

Then, going to a deeper level of analysis, we should understand how the model got to make the decision that ended up in that harmful action. Was it a logical step from what the agent was asked to do in the first place? If that is the case, the person who started the agent might have some responsibility.

## AI agents are not faster employees

This leads us to our second insight; **AI agents are not faster employees**. Hence, they should not be treated as employees. The agents are autonomous systems, not persons, and as was said, they are not accountable for their actions. Then, should they have the same change power and access level as someone who is assuming responsibilities for their actions? The answer is **no**; the organisation should define different workflows and procedures for the AI agents. This process starts with defining the role of AI agents in the organisation and their interaction with the human employees.

| Persons | AI Agents |
| --- | --- |
| Judgement | Execution |
| Standing privileges | Just-in-time privileges |
| Can explain after the fact | Each action must be fully logged |
| Reputation at risk | No reputation |
| Can be held accountable | Not accountable for the actions |

## What is an AI agent?

It is likely that you are used to interacting with AI via chatbots. In that approach, the user sends a message to the AI entity, a Large Language Model (LLM), and gets an answer generated by the model. By complementing the model with harnesses, we get an AI agent. An AI harness is a software infrastructure and orchestration layer that wraps around an LLM to turn raw reasoning into reliable, autonomous action. The harnesses provide memory, tool execution, feedback loops, and safety guardrails to the intelligence and decisions provided by the model. This combination possesses a characteristic known as **agency**, which is defined as the ability to make decisions and act independently. We no longer have a model generating text, we have a model taking part in a loop where its outputs can cause further actions.

Let us start defining the levels of AI agents that we can have in the organisation.

## Local agents

These are the ones used by engineers and other employees to support their tasks and achieve their goals. They run on local computers and are fully supervised and under the control of the employee, who is fully responsible for their actions. It is the user the one making decisions here, can the agent only plan changes and the employee will execute? Should the agent be allowed to make changes directly? Those are the main questions that the employees should ask themselves. Let's follow this example, a software engineer has been assigned with the task of changing the colour palette used on the website the customers access every day. Before AI agents, the engineer would contact the designers to get the new colours and would explore and review all the code related to the website to update and match the new website branding. Finally, the code changes would be pushed into a source code repository, so they get integrated in the code base and released for them to be available to the users. With the irruption of AI agents, the engineer's workflow might have changed considerably. When the new task is picked up the engineer can simply write a prompt for their preferred AI coding tool and wait for it to make all the changes. But there is something that remains unchanged, the changes are still being pushed to the source control repository under the engineer's name. That means that he remains responsible for whatever the agent does. In other words, in this case, AI is just a tool that the engineer uses to achieve the goals. Anyway, you might be wondering if there is anything that we can do here to add controls and mitigate risks. And yes, there are things, some of them I hope you already had in place even before using AI!

In the case of code changes you can enforce commit signing using methods that require fingerprint reading or similar to ensure that regardless of who wrote the code, the engineer needs this manual step to finish the code submissions, and the agent cannot do that autonomously. Besides that, it is advisable for your organisation to keep immutable audit logs for every change, to know who changed what and when.

## Autonomous agents

In this scenario, the AI agents are not a tool to support employee tasks, but they are deployed and used as independent productive units. One way to set up AI agents is to give them access to the project management and issue-tracking tool so they can assign tasks to themselves and start working on them. The question we should answer when approaching this strategy is: how far do I want the agents to get? Should they only read tickets or also write new ones based on their findings? Should they only write code and submit pull requests for engineers to approve or should there be agents also reviewing the pull requests? Should they be allowed to deploy changes and alter environments? In that case, only development, QA or lower environments, or should they also be able to deploy to prod?

These questions and many more are the ones that you need to ask yourself and ask your team to take advantage of the AI productivity boost but maintaining a controlled and supervised environment. In this and in the following posts we are going to tackle those questions and others to help you find the answer that best fits your needs and requirements. But let's start discussing about access, about **the permissions problem**.

## Permissions, the first control layer

As it was already mentioned before, one of the main differences between employees and AI agents is the accountability for their actions. For that reason, we concluded that AI agents are not faster employees. So, the sensible thing to do is to have different user management policies for employees and AI agents. Notice that the word used is policies, not permissions, even in the case a human user and an AI agent end up having the same permissions, the workflow and analysis should be different when we need to onboard a human employee or a new AI agent. The policies defined should consider and protect accordingly AI agents' peculiarities that we discussed above, no reputation to keep up and lack of feelings such as guilt and empathy. So instead of asking *"what can this identity touch?"* (the human question), we should ask, *"how much can it do without checking back in?"* (the agent question). In other words, permissions are important not only because they tell you what you can do, but because they set your limits too. In the AI world the latter is far more important than the former. Let's see some examples:

For humans we should set up approval gates based on judgment, should we do this or that, is this implemented correctly, and so on. For AI agents, approval gates must be based on reversibility. Irreversible actions or changes with high blast radius like deletes, sends, deployments to production or spending money, should involve a human confirmation regardless of how confident the agent is.

Employees can have standing privileges based on their role. AI agents will be more contained with just-in-time, per-task grants. If the task is to update tags on compute instances, it should only be allowed that action and for a limited amount of time during which the task is expected to be completed.

The level of audit logs that we need to store for humans and AI agents is also different. For the former, knowing the name of the person and the action executed is enough. For the latter we should also log the tools used and the input, prompt or reasoning behind the action. As we won't have someone to go to ask after the fact in case of an incident, we should keep as much information as we can about the AI agent's actions to be able to understand why and how each action was executed.

## Who are you? What do you need to do?

The key fact behind all of this is that ***governance starts with identity***. In every organisation, to maintain control and knowledge about what is happening, besides knowing the action or the task being executed, we need to know who is executing it. Signing a multiyear contract with an AI provider for tens of millions of pounds might sound crazy if the one signing it is a software engineer, no matter how senior that person could be. But it is not crazy at all, and no one will be surprised if the one negotiating that contract is the company's CTO.

The example above might sound extreme, but it is the basis of any practice, rule, directive or guideline you would use to establish governance in the organisation. You cannot scope, audit or revoke permissions if you cannot identify the actor using those permissions.

Identity gives meaning to audit logs, try to imagine how useful it would be to have a bunch of audit logs and not knowing who performed each action. This is extremely important, but it is even more in the case of agents as you cannot ask later, *"who did this?"*, *"why did you do it?"*.

Without properly identifying actors and matching permissions, kill switches or fast revocation are not possible. Because you will not be able to cut off the identity causing problems without disrupting or taking offline the whole system.

The least privilege principle works on the premise that actors are identifiable. Narrow permissions involve narrowing roles, users and tasks. Broad identities force broad permissions grants.

Identity is not another governance control. It is the foundation that makes every other control possible. Permissions cannot be scoped, actions cannot be audited, accesses cannot be revoked, and failures cannot be contained if you cannot identify the actor behind them. In the age of AI agents, governance does not start with deployment pipelines or security policies. It starts with understanding: who is acting, and under what authority.
