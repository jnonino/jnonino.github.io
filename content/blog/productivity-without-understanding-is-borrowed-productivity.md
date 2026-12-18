---
title: "Productivity without understanding is borrowed productivity"
date: 2026-09-12
description: "AI should accelerate learning and increase productivity, but it should not replace the experiences through which engineers develop judgement."
author: "Julian Nonino"
draft: false
tags:
  - AI Agents
  - Junior Engineers
  - Productivity
  - Engineering Leadership
---

> *It is 2019, a recently graduated engineer joined the organisation, and it is time to pick up the first task, build a new API endpoint to retrieve the number of users who accessed the platform in the last three days. The engineer starts by reading the code. Finding out how to run the platform locally to try it out. Exploring the different environments and how changes can be tested. Makes some changes, code does not compile, so makes more changes. Now tests are not passing, and they need to be fixed. She starts navigating in pages like Google, Stack Overflow and related sites, looking for a solution. Once the tests are fixed, the new code needs to get deployed. The engineer makes a mistake which breaks the development environment and after several hours of debugging and a productive chat with a senior engineer she gains a better understanding of the system architecture. From there she fixes the mistake and discovers why some things work and other things do not. Finally, the new feature is ready to go live.*

That is before AI agents, now let us get into a different scenario.

> *It is 2026, a junior engineer picks up a new task, building a new API endpoint to retrieve the number of users who accessed the platform in the last three days. The engineer opens the AI platform approved by the organisation and starts typing a prompt writing down what the AI agent should implement. The agent starts exploring the repository, scanning what is already there and proposes an implementation. He reads that proposal and tells the agent to start implementing the new features. In following prompts, the engineer asks the agents to add tests and look for potential edge cases. The agent finds errors and implements the corresponding fixes. After that, the engineer authorises the agent to deploy the changes in the QA environment and each error that he sees in the logs, he just copies and pastes those errors in the prompts for the AI agent to fix them. Finally, the new feature is ready to go live.*

Both scenarios start with a junior engineer working on a new feature and end with the change deployed in production and available to the users. The second one, with the use of AI agents, could win in most of the aspects, faster, more efficient, fewer mistakes, etcetera. But the first one does not only produce a new feature, but it also allows the engineer to develop judgement. AI should accelerate learning, it should increase productivity, but it should not replace the experiences through which engineers develop judgement.

## So, what do we do with the juniors?

I think juniors should be exposed to software development, or whatever the task is, without AI first, or with very limited usage, for example to speed up repetitive tasks.

The idea behind this is to allow them to learn the internals of the system, the organisation, and how to define when an agent is doing something reasonable or not.

## Productivity in the AI era

Traditionally engineers' and teams' productivity were measured through the number of deployments executed, the amount of pull requests raised, the sum of story points burned in a sprint, the lead time to create and deploy a new feature, and more. All these metrics can be increased with the use of AI. But that does not necessarily mean the organisation is becoming more effective. Comprehension debt is the other side of the coin. The question is whether the organisation still understands, operates and evolves what it is producing. Productivity takes on another dimension when the fastest agents of change are not human. Understanding is the key when measuring productivity in the age of AI agents. Because **productivity without understanding is borrowed productivity**. And it is not only about what could happen if the AI tools are not available any more. We should also reflect on the purpose of the organisation and how we interact with users. Without understanding, how do we know that we are satisfying the need that triggered the existence of the organisation? Slowing down AI is not a sensible, or presumably even possible, choice. The new aim for the organisation is to increase the rate of understanding, which becomes the pillar that underpins the boosted rate of change.

There are old school practices that are even more helpful in the AI agent's era than ever before to increase the rate of understanding. Starting with decision traceability, the organisation should keep a record of all decisions. Being able to go back and review the alternative paths explored and why one was chosen over the others is extremely helpful to gain understanding about a system. Alongside decision tracking we find audit logs. We do not only need to be able to understand why something was done. We should also be capable to know who performed each action and when, especially if the actor is an AI agent. This information is essential to look back and piece together the events that explain the system's current state. To make it even more useful, keeping explicit ownership for each part of the system contributes to accountability and encourages owners to get involved and control what should be changing and when.

Release notes and other ways of making changes visible is another big contributor to understanding. The organisation can enforce a meaningful versioning strategy with detailed release notes before anything is deployed and available to users.

Another aspect is the reproducibility of the environments. Besides being a great platform engineering practice that ensures compatibility between the environment where the system is developed and tested and the one where it is offered to the users, this approach helps to gain understanding because knowledge acquired for one of the environments can be directly applied to others.

To conclude, the software engineering and platform engineering practices developed through the years in the industry, instead of becoming obsolete in the age of AI agents, are more important than ever. And we need to ask ourselves, if we accept that AI agents will generate enormous amounts of change, how do we constrain, control, and contain what they can do?
