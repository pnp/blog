---
title: "One Copilot Studio agent for chat and phone: keeping phone habits out of the chat window"
date: 2026-12-01T08:00:00+01:00
author: "Elliot Margot"
githubname: OwnOptic
# don't change
categories: ["Community post"]
# link to the thumbnail image for the post
images:
- images/header.png
# don't change
tags: []
# don't change
type: "regular"
draft: false
---

In a test chat, my agent wrote my order number as "4-8-2-1-3".

Going digit by digit is the right habit on the phone. In a web chat window, it looks like the agent is dictating to someone with a notepad. Three lines of instructions fixed it. Making the same agent sound right on the phone took listening to the calls, because the transcript doesn't tell you how a number is read out.

This is what I changed, with the exact instructions, so you can reuse them.

## The agent

Copilot Studio has a [Customer Conversation harness](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/overview-customer-conversation) for agents that talk to customers over chat and phone. I used it to build a customer care agent for Contoso Outdoors, a fictitious store.

I described the agent in one sentence, and Copilot Studio generated a primary agent with three sub-agents, each with its own skill:

![Build canvas with the primary agent routing to Delivery & Shipping, Returns & Exchanges and Order Status & Tracking](images/build-canvas.png)

The primary agent reads each sub-agent's name, description and instructions to decide where a message goes. In practice, the description is your routing rule, so write it in a way that no two sub-agents could claim the same request.

Here's the finished agent in four minutes. The customer checks an order in web chat, then calls the same agent and swaps a backordered stove before a camping trip:

<video src="images/demo.mp4" poster="images/demo-poster.jpg" controls="controls" preload="none" style="width: 100%;"></video>

*About the demo: the order is fictitious and lives in the agent's instructions, and a demo-only instruction lets the agent apply the changes itself. In a real deployment, those would be tools connected to your order system. The caller is a synthetic test voice. The agent's voice is what the harness produces. The call is one continuous take, with long pauses shortened.*

## Why chat sounded like a phone call

The primary agent's instructions have three tabs: **General**, **Voice** and **Chat**. General applies everywhere. The other two [add guidance for one channel](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/authoring-instructions-customer-conversation) on top of it. Right after generation, my General tab was filled in, and the other two were empty:

![Instructions panel with the General, Voice and Chat tabs, with the Voice tab selected and empty](images/instruction-tabs.png)

In the Preview tab, web chat gave me this:

![Web chat preview where the agent writes the order number as 4-8-2-1-3](images/preview-web-chat.png)

The cause was one line in the generated **General** tab, under a "Voice interaction guidelines" heading:

```text
Spell back critical data (names, order numbers, confirmation codes) digit-by-digit.
```

That's good advice for a call. But General applies to every channel, so chat followed it too. When you review a generated agent, read General line by line and ask whether each line belongs to one channel only.

## Fixing chat

I added three lines to the **Chat** tab:

```text
Write for a screen, not for the ear.
Show order numbers, dates and amounts as written values: order 48213, not 4-8-2-1-3.
Keep replies to two or three short sentences, and use a numbered list only for steps.
```

![Instructions panel with the Chat tab selected and the three lines filled in](images/chat-tab-filled.png)

Then I started a **New test session**, because context from the previous session otherwise carries over. I asked the same question in two fresh sessions, and both times the order number came back the way a reader expects:

![Web chat preview where the agent now writes order 48213](images/preview-after-chat-tab.png)

## Fixing voice means listening

The **Voice** tab got the mirror image, so the phone behavior is deliberate instead of accidental:

```text
Speak in short sentences, no more than two or three per turn.
Read order numbers digit by digit and confirm them back before you act on them.
Never read out lists, links or email addresses; summarize them instead.
Spell out every number in words, never as digits: order and tracking numbers one digit at a time, like four eight two one three or C F seven seven three one two two zero eight; amounts, house numbers and dates as you would say them, like ten dollars, number twelve, or March fourteenth.
```

The last line is the one I couldn't have written from the transcript. It came from listening to the calls:

| How the number was written | What I heard |
|---|---|
| Digits with dashes, "4-8-2-1-3" | The dashes, read out loud |
| Digits separated by spaces | Amounts and house numbers spaced out too: "1 0 dollars", "number 1 2" |
| Every number spelled out in words | Neither problem |

## Before you put it in front of customers

Two more things I'd check early:

- **Set up the handoff.** The agent panel has a **Human handoff** section that shows **Needs setup** until you choose a method. Mine wasn't set, and when I asked for a person in web chat, the agent offered to connect me and stopped there. Choose the method, then test that path first.
- **Decide how the agent knows who is calling.** Speech channels [don't support end-user sign-in](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/overview-customer-conversation#key-concepts). My demo agent asks for the name, delivery address and date of birth, and only shares the order when all three match. That's enough for a demo. The [biometric authentication](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/tools-prebuilt-customer-conversation#biometric-authentication) option is the stronger check.

![Dialog to choose a handoff method: Teams chat, Teams Phone, Email or Customer Engagement](images/handoff-methods.png)

## A quick test for your own agent

1. Read the General tab and move every line that only makes sense in one channel to that channel's tab.
2. Ask the same question in chat and by voice, each in a new test session.
3. Use a question with an order number, an amount, a date and an address in the answer.
4. Listen to the voice answer with the transcript hidden. If you have to look at the text to understand it, so would your customer, and they can't.

Screenshots and labels are from late November 2026, and the documentation calls the Voice tab "Speech". If you're choosing between harnesses, start with [the comparison on Microsoft Learn](https://learn.microsoft.com/microsoft-copilot-studio/harnesses-overview). For a full step-by-step build, try the Customer Assist Agent lab from the [Copilot & Agents Bootcamp](https://microsoft.github.io/mcscatblog/posts/copilot-agents-bootcamp/).

What did your agent say out loud that looked fine on screen? I'd like to hear it.
