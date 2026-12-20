---
title: The AI Telephone Game
date: 2026-12-20
subject: General
topic: Artificial Intelligence
weight: 1
tags:
  - ai
  - communication
  - productivity
  - opinion
summary: Your AI writes the message, their AI summarizes it, and information gets lost at every step. Why it's better to just write it yourself.
---

## Using AI to help us write (and read)

When we need to write a message to someone (boss, client, colleague, etc.), we might be tempted to use AI as a way to write a more "formal" or "better" message. There could be multiple reasons for using AI. We may think it can write better than we can, we may just be too lazy to write it ourselves, or for some other reason. So we send a prompt to our favorite LLM:

```
Make this message sound more professional and polite. Focus on the most important details:

<a-short-message>
```

And voilà! We get a message better than we could have ever written, and we have saved a lot of time! We feel very productive and go about our day.

But is it really better? Let's imagine we're on the other side and we have received an AI-generated message. That message is probably a wall of text, so what do we do? Do we read all of it? Of course not. Who has time to read a wall of text that could be summarized in two sentences? So what usually happens is we copy the message and send a prompt to our favorite LLM along the lines of:

```
Summarize this email in one paragraph, extract the most important information, ignore all the fluff.

<some-very-long-message>
```

Again, we are faster and more productive than ever: we have compacted a message that would take us 30 minutes to read and understand into a bite-sized paragraph that takes us 30 seconds to read. We feel very productive and go about our day.

## An analysis of communication with and without using AI

Let's consider two ways to communicate, one using AI and one without, and try to figure out which one is better. I will use some terminology from information and communication theory here, but I will try to keep math out of the discussion as much as possible. As a result, my discussion will be less rigorous but hopefully easier to follow.

The diagram below shows how we would communicate when using AI.

```mermaid
---

title: Communication using AI
---

flowchart
Sender[Sender] --> |1. writes prompt| AI-1[Sender's AI]
AI-1 --> |2. generates message| Reader[Reader]
Reader --> |3. forwards message| AI-2[Reader's AI]
Reader --> |4. writes summarization prompt| AI-2
AI-2 --> |5. generates summary| Summary[Summarized Text]
Summary --> |6. is read by| Reader-2[Reader]

```

Without using AI, we can reduce this process to two steps.

```mermaid
---
title: Communication without using AI
---
flowchart LR
    Sender[Sender] --> |1. writes message| Text[Message]
    Text --> |2. is read by| Reader[Reader]
```

You might say, "Sure, there are fewer steps without AI, but does that make it better?" My answer is that the fewer steps there are, the less likely we are to lose information. I can already hear another objection: "But what about the productivity gains and time savings from using AI?" To that I say: are we really more productive if our messages cause misunderstandings? Are we saving time if we waste someone else's time trying to understand our message?

### How do we lose information in communication?

Those arrows are called channels, and every channel (except maybe theoretical ones) has a possibility of loss associated with it. Some examples of channels could be wires or a Wi-Fi signal used for digital communication, or air used for spoken communication. We usually lose information because channels have some sort of noise. For example, compare talking to someone in a quiet room versus a busy café. You will ask your talking partner to repeat themselves much less often in a quiet room. You can think of sending a message through multiple channels as playing a game of telephone: the more people (channels) you have, the higher the chances are the message gets lost along the way.

So let's see how we could lose information when communicating using AI (for the steps refer to the diagram above).

#### Communication using AI

1. The sender may not write a sufficiently good prompt to express their thoughts
2. The sender's AI may add unnecessary text, or hallucinate
3. The reader may not copy the whole message to their AI*
4. The reader may not write the best possible prompt to extract only the relevant information from the message
5. The reader's AI may miss important information from the message, or hallucinate
6. The reader may misunderstand something from the summary

\* I'm only including this for the sake of completeness, since I said every channel has some possibility of loss and this is possible, but I don't consider it a very big risk.

#### Communication without using AI

1. The sender may not write a sufficiently good message to express their thoughts
2. The reader may misunderstand something from the message

So, as we can see, even if we use a superintelligent AI that works perfectly, the most we can achieve is conveying the same amount of information we would without using AI. But since the AI we actually use doesn't always work perfectly, most of the time we lose more information in the process of going from prompt to AI text to prompt to summary. The only thing we "gain" by using AI here is feeling more "productive" and wasting compute when it could be used for something better.

## Is it ever okay to use AI for writing messages?

In my opinion, not for writing the message directly. You might use AI to proofread your message, or change the tone, but not to write it for you. That said, in my experience, AI-generated text is harder to read, even if you only used it to change the tone.

There are cases when you might use AI to come up with the answer, for example using AI to research something, and then writing the answer yourself, including your opinions. This is also okay. But just forwarding the AI answer is never okay, because if someone has asked you something, they need an answer from you; if they needed an answer from an AI, they would ask the AI themselves.

[Don't paste the AI](https://dontpastetheai.com/) explains this part much better than I do and is also worth reading.

## And what about summarizing messages with AI?

Well, a summary almost by definition cannot contain all of the information in the original message. But if you're getting hit with hundreds of AI-generated messages, I don't think you can handle them any other way than by using AI to summarize them. So keep this in mind too: when you choose to use AI to write a message, you're making a choice for the recipient as well. They have to use AI to read it, and at that point it might even be better to just send them the prompt you were going to send to the AI.
