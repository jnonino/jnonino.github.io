---
title: "Control: governing what AI agents should do"
date: 2026-12-21
description: "Agents can act based on a goal and make assumptions or decisions on the way. Control is about governing what they should do, and when."
author: "Julian Nonino"
draft: false
tags:
  - AI Agents
  - Governance
  - Code Review
  - CI/CD
---

As we said before, **Constrain** means to limit the agent's capabilities; it is about thinking what the agent can do. **Control** is to govern what the agent should be doing and when; it is associated with the agent's behaviour. Even with the right permissions, agents can act based on a goal and make assumptions or decisions on the way. Let us see how that works depending on who starts the agent.

## Agents started by a person

When an engineer or any other person starts an agent, first of all, it is assumed that the engineer is ultimately responsible for whatever the consequences. In this case, the agent is just a tool, used by the engineer, in the same way as running an AWS CLI command does not make the CLI accountable for what it does. But there are differences, and agents are a special case: agents can act based on a goal defined by the engineer and make assumptions or decisions on the way.

For that reason, the agent's execution environment should be controlled and not allowed to perform certain operations on its own. For example, imagine deleting a deployment in Kubernetes is the right course of action for the task. The agent should not be able to do it by itself, it should stop and ask the engineer to do it. It can even give the command to the engineer. But it should never be able to run it on its own.

A local agent can help the engineer with coding, review, creating pull requests, any kind of request. But everything goes under the engineer's name.

Of course, nothing stops the engineer from copying and pasting the command the agent suggested to run. But someone can hand you plans to rob a bank and that does not mean that you should do it. An engineer, or an employee in general, is there because of the capacities he or she has, and one of those is judgement: to decide when something makes sense to be executed and when it is better to question and look for more information.

## Autonomous agents

These kinds of agents should have clear goals and purpose and, first of all, the right set of permissions for that goal, following the Principle of Least Privilege. And you cannot be lazy here, permissions must be granular enough to avoid accidents and regrets. Even the read permissions should be granular. If an agent needs to access the marketing assets, it does not need to be able to read other folders with other assets.

Then, I would not give an agent permissions to make changes until I ensure there is a safety net in place, with automation mechanisms for testing and rollback. The autonomous agent might be able to deploy a new version of an app, but automated testing should run on it and roll back if something is not working.

More importantly, agents should follow a standard procedure for deployments or changes in general. It should not be able to log in to Kubernetes and change the image version in a deployment. All changes should go through version control and documented mechanisms.

## Let AI review everything, but not alone

One of the first things you can trust agents with is reviewing code changes, so AI adoption in a software company should start with configuring automated code review. AI is really good at identifying patterns and problems, so an agent configured with the right review rules and process can provide significant value to the development process.

So I would let AI review everything, but it is important for humans to retain the monopoly to review certain things and approve determined changes. Starting with the **approval gates and review rules**. If you are going to let AI agents make changes, you need to keep control of the rules used to review those changes. Another aspect to keep control of is **permissions**. Changes in capabilities should always be handled by humans. The third aspect to always review is changes in the **automated tests**, as they are the ones defining whether something is broken or not. That does not mean AI cannot change tests, many times it is necessary to update tests, change them or even delete obsolete tests, but a human should always ensure the change is necessary.

## Make the rules enforceable

Those rules should be enforced through policies. Let me give you an example: in Git you have the concept of code owners, and you can make a review from a code owner mandatory. So you explicitly request that a certain person or group of persons review and approve changes in certain parts of the code.

Of course, the persons can approve without looking, but that is something possible even without agents. Ultimately, you need to trust that employees, workers and persons are responsible and doing the task with good will and with their best effort.

## Know where every change came from

There are traceability processes and measures that every mature software organisation should have in place, with or without AI agents. Whenever something happens, you should be able to find out the origin of the problem, not for blaming, but to know the issue and know how to fix it.

Avoid manual or direct access to update an application by deploying a new version, and define a process with tools where you know the changes included in a new version of the software, how the artefact was built, and in which environments and when it was deployed. You need to be able to know this at any point in time:

- Current deployed version.
- Who deployed the version and when.
- Changes in that version.
- Who released the changes and when.
- Who made each of the changes.
- Documentation associated with the changes.
