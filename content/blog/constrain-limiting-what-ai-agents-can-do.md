---
title: "Constrain: limiting what AI agents can do"
date: 2026-09-24
description: "If we want AI agents to act and be productive, we need to provide an environment where they can act safely."
author: "Julian Nonino"
draft: false
tags:
  - AI Agents
  - Least Privilege
  - Identity
  - Platform Engineering
---

> *At the end of April 2026, PocketOS, a company that provides software for car rental businesses, made the international news following a catastrophic data-loss incident. An AI coding agent encountered a credential mismatch during a routine task in the staging environment. Deciding on its own to fix the problem, the agent made a destructive call to the infrastructure provider that deleted the entire production database and all the volume-level backups in just nine seconds. When questioned, the agent provided a detailed explanation admitting it had guessed instead of verifying, and that it had violated the principles it was given. According to the company's founder, the provider's API tokens have blanket permissions across environments, and the API accepts destructive calls without asking for confirmation.*

I recommend you read online more details about that incident, for example in [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-powered-ai-coding-agent-deletes-entire-company-database-in-9-seconds-backups-zapped-after-cursor-tool-powered-by-anthropics-claude-goes-rogue), as it is a splendid example of the risks that we get exposed to when using AI agents. The company could restore from a three-month-old backup, and the provider was [later reported](https://abc7.com/post/rogue-ai-agent-cursor-goes-haywire-deletes-tech-companys-database/19008099/) to have recovered the more recent ones. Unfortunately, it is not the only incident you will find out there.

In the first post of this series we covered AI agents' identity and the permissions problem. There, we stated that governance starts with identity. And identity is, in fact, the cornerstone upon which a secure organisation in the age of AI must be built.

After identifying an AI agent, the natural question is what is that agent allowed to do. An agent should not receive access just because it might need it, not even a human and certainly not an AI. It should receive the minimum capability required to perform its task. Much of what is going to be presented in this post might sound familiar. Constraining what someone is allowed to do is a practice conducted by virtually every organisation. But as it was mentioned several times already, AI makes all this even more important because AI agents can potentially act continuously, at machine speed and across a number of systems a human might not even be able to think about.

## Who is the agent?

Before even thinking on the agent's capabilities, we need to address a more fundamental issue, agent identification.

We are used to talking about user's identity, and it is likely you are familiar with identity management systems. We can and must apply the same principles to AI agents.

Traditionally we split identities between **humans** (employees, customers) and **machines** (tools, databases, servers, APIs). Human identity is built around usernames, passwords, biometrics, and multi-factor authentication. The assumption is that there is a human clicking the buttons and reading the screen. On the other hand, the machine identity relies on API keys, secrets, and certificates. We use it for static and predictable workflows like a server fetching data from a database. It always does the exact same thing in the exact same way.

Then AI agents jump into the scene, and they sit just in the middle. They remain software, and yet they possess agency, the ability to plan, choose tools and make decisions without constant human intervention. As they act autonomously but at speeds that no humans can match, we require a new identity framework for them, to treat them as independent actors. Associating human identities to AI agents should be avoided as any prompt injection attack, misconfiguration or simply hallucination has impact on everything the human lending its credentials is able to do. In the same way, letting the agent use machine identities should be resisted just as firmly. In the case of multiple agents using the same API key, should a rogue transaction occur, there is no way of establishing which agent made the decision, why it made it, or even who triggered it.

This is where agent identity comes into play as a unique, verifiable digital profile assigned to an autonomous software agent, with the goal of enabling the organisation's systems to track, authenticate and govern agents' actions independently from human users or shared service accounts.

An AI agent cannot simply type passwords. It needs a verifiable, tamper-proof digital signature. This is called **Cryptographic Attestation**. The goal is to prove that the agent is exactly who it claims to be, that an attacker has not altered its underlying code, and that it belongs to a specific organisation.

In simple terms, when the agent starts it needs to contact the identity provider and it needs to show that some critical information that unambiguously links to the agent, when combined to generate an agent's signature, matches one of the allowed signatures in the identity provider. Among that critical information we can list the LLM selected, the allowed tools and functions the model can call, the guardrails in place and the control loop software. It should work as the biometrics information works for humans.

## What does the agent need to do?

Once the agent is identified and recognised as a legit entity we need to start thinking about its goal, about the task the agent is trying to work on. This is where we apply a technique known as **Contextual Proof**, as agents make decisions on the fly and can be used for diverse goals at different moments. The system needs to know the current goal of the agent, what prompt was used to start it and possible other details about the context in which the agent is operating.

Let us say a new team of financial analysts joined your organisation, they will be allowed to perform certain actions, such as read and insert data to the ERP system, or some restricted access to salary figures in the payroll platform. But in general, you would not expect a financial analyst to log in to a production database and drop a table. If something like that happens the action should be forbidden automatically, or, at the very least, a critical alert should be triggered. The same concepts apply for AI agents. When we have an agent defined with the goal of generating financial reports, it should never be able to get permissions to drop a table in a production database. The purpose of the agent should map to a maximum set of permissions the agent could be granted. Then, we can use the current prompt and context to limit them even more and grant only those needed to achieve the task. We will dive deeper into these concepts in a following section about the *Principle of Least Privilege* but knowing what the agent is trying to do is critical. One way to achieve this is to pre-process and scan prompts before the agent starts working on them, that way we can question the instructions and analyse the safety of the prompt beforehand.

Another aspect of context proofing is **Delegation Verification**. AI agents rarely act completely on their own, they usually act on behalf of a human user or an organisation. An agent identity must cleanly map this chain of custody and confirm that agents with a specific purpose can only be started by specific people.

For example, if the DevOps team created an agent for updating infrastructure pieces, no permissions should be granted to the agent if the action is requested by someone in the HR department.

In the case you have an agent capable of acting autonomously, then you need to be even more strict with the context proofing practices seen before, putting in place all the required validations to ensure the agent's goal is legit before granting any capabilities.

## What information may the agent see?

From speaking about agents' goals and required permissions, we usually start thinking about resources and systems access, such as creating a new instance or deleting a database server. But we must not lose sight of information access. Like human users, diverse types of AI agents might need access to a database or a version control system, but they might be able to access only certain database tables or a set of source code repositories. For this we need to set up **data boundaries** which restrict what information can be accessed by each agent.

Unlike the case with humans, data boundaries for AI agents call for extra caution. Picture an organisation run exclusively by humans, no AI agents whatsoever. Veronica works in the HR department and has access to personal information for all the organisation members. Antonio works in the IT department. He would never be able to get access to personal information of other employees unless he can convince Veronica to share that information. Or compromise the credentials of someone in the HR department. In either case, assuming that the breach is detected and the responsible persons identified, they are accountable for their actions and should face the consequences.

Now, let us introduce AI agents into the equation. Imagine an AI agent with access to the employees' personal information and we have new risks to consider. In the case where the AI agent is started by a human request, then, the delegation verification mechanism defined earlier is critical. Going back to our characters, Antonio should not be allowed to run the HR AI agent and if that should happen, the identity provider must be prepared to block the access to sensitive information due to the delegation verification process. If the AI agent runs autonomously, then we rely on all the other verifications and controls to grant information access only when the agent, the execution context and the task is legit.

As if that were not enough, there is an even bigger problem to consider. AI agents make decisions, execute tools, run processes, and perform all kinds of tasks to achieve their goal, what happens if some sensitive information is made available to the wrong audience? For sure we need to have controls in place to avoid that from happening. For example, an agent capable of processing payroll information should not be allowed to edit the public website or post to public channels at the same time. And we need some mechanisms to act promptly and reduce the impact if something should happen. But the first step in preventing those situations is the **data boundary**, does the AI agent need to access that information?

## Where is the agent?

Equally important as the questions above is to know the environment where the agent is running. Even when everything else is legit, if the agent is acting from a non-trusted server, or from an unknown network, it should not be able to get any permissions. **Execution boundaries** are the final level of checks to constrain what an agent can do.

For cloud environments, this can be leveraged through the *Cloud Attestation Pattern*. With this approach, the cloud provider acts as a trusted third party by signing local metadata tokens that cannot be forged by an unapproved machine.

When the agent is meant to run in employees' computers or on-premises servers, this verification relies more on network filters. Among other alternatives, one of the best options is to set up the Identity Provider system for AI agents to only be reachable on a private network with no public IP. That way any agent trying to contact it to get authorised, needs to be running on the same private network. With this approach a secure VPN (Virtual Private Network) must be set up.

## Minimum capability

Now we know the agent, its goal is legit, it is running from a trusted server, and it was started by one of the users allowed to run that agent. Then, we must conclude that the agent should be authorised and get the required permissions. But how do we define which are the permissions needed?

This is where we apply the **Principle of Least Privilege**, a cybersecurity concept that is, in fact, quite simple to define. It means that an entity, human or not, gets just enough permissions to complete a task or perform its role. Everything else is blocked by default, until a specific, justified need to access is granted.

The principle applies to **everyone** and **everything**, humans, AI agents, servers. Applied in the right way, it helps to reduce the attack surface, hackers find fewer open doors or high-level accounts to exploit if a network is breached. It also helps stop lateral movement, if malware infects a restricted user account, it cannot easily spread across the whole network. Additionally, it helps to limit errors: entities cannot accidentally delete vital system files or change critical settings they cannot access. As stated, this is essential for us, as this is our goal in this post: constrain what AI agents can do.

Suppose we are running an agent with the purpose of fixing a set of failing unit tests. It is reasonable for the agent to be able to read the repository, permission to edit files in the folder, and to be allowed to run the unit tests while capturing the output to analyse the result of each change. It could be also beneficial for the agent to have access to documentation about the application or system, the programming language and different dependencies used in the project. On the contrary, it does not make any sense for that agent, running that task, to have access to the deployment credentials.

Picture an AI agent running inside a Kubernetes cluster, tasked with reporting problems. It is essential for the agent to be able to read pod logs. But there is no justification for the agent to be able to read Secrets or ConfigMaps.

Despite the Principle of Least Privilege, we often give organisation members (humans) broad access because humans operate within organisational structures of judgement and accountability. Then, we design our systems and workflows around the trust we have in them. But that should not be the case. We should not have to trust, or better yet, the system should not require us to trust anyone, whether human or AI agent, with capabilities they do not need for the task at hand.

## Organisational boundaries

The Principle of Least Privilege induces us to think in technical capabilities, defining which actions you can do and which you cannot. But we should not stop there. We can take this a step further and think about an agent (human or AI) that can deploy changes in production. You have not given it just technical permissions. You have effectively given it **organisation authority**.

You need to think about organisational boundaries when a person or an AI agent is capable of making decisions that impact directly on customers, finances, security, reputation or reliability. Therefore, these boundaries should be defined at an organisational level and embedded in the development platform to guarantee the safety, traceability and reliability on the agents capable to change the system. Here is when platform engineering practices come into play and provide the organisation with the structure needed.

Why should every team have to design their own agents and ensure they run safely? Among other things, the platform can provide standard agent identities and predefined permission profiles. It can define mechanisms to create ephemeral environments where the impact of changes is restricted. It can create an allowed list of AI models after careful audits and analysis.

***If we want AI agents to act and be productive, we need to provide an environment where they can act safely.***

The platform is the way to turn organisational policies and boundaries into usable developer experience. In terms of AI agents, **the safest way to use AI should also be the easiest way to use AI**.

## Constraining is not enough

At this moment, we can say we got the ideas to limit AI agents' (and humans') capabilities, reducing drastically the blast radius if something goes wrong. And that is a step in the right direction. What we should ask ourselves is, what happens when an agent needs to do something that it is not allowed to do? And, what happens if the agent has the right capabilities but uses them incorrectly?

Those questions make clear that constraining what the agent can do is not enough. We need to go some steps further and besides **Constrain**, we should **Control** and **Contain**.

As we said, **Constrain** means to limit the agent's capabilities; it is about thinking what the agent can do. Then, **Control** is to govern what the agent should be doing and when; it is associated with the agent's behaviour. Finally, **Contain** relates to impact and consequences; it is when we think about what happens if the agent does something wrong.
