---
title: Should we use AI to write our messages to other people?
date: 2026-12-18
subject: General
topic: Artificial Intelligence
weight: 1
tags:
  - ai
  - communication
summary: An exploration of using LLMs when communicating with other humans.
---

## Using AI to help us write (and read)

We might use AI as a way to write a more "formal" or (in our mind) "better" message to our boss, colleagues, clients, or maybe even (but hopefully not) to our friends and family. We might consider this the professional thing to do, since we consider that AI can write better than us, and why send our bad writing when we can use AI to write a better message? So we send a prompt to our favorite LLM:

```
Make this message sound more professional and polite. Focus on the most important details:

<a-short-message->
```

And voilà! We get a message better than we could have ever written, and we have saved a lot of time! We feel very productive and go about our day.

But is it really better? Let's imagine we're on the other side and we have received an AI written message. That message is probably a wall of text, so what do we do? Do we read all of it? Of course not, who has time to read a wall of text that could be summarized in two sentences? So what usually happens is we copy the message, and send a prompt to our favorite LLM along the lines of:

```
Summarize this email in one paragraph, extract the most important information, ignore all the fluff.

<some-very-long-message>
```

Again, we are faster and more productive than ever, we have compacted a message that would take us 30 minutes to read and understand into a bite sized paragraph that takes us 30 seconds to read. We feel very productive and go about our day.

## An analysis of communication with and without using AI

We will discuss two modes of communication, one with using AI and one without using AI, and we will try to figure out which one is better. I will use some terminology from information and communication theory here, but I will try to keep math out of the discussion as much as possible. As a result, my discussion will be less rigorous but hopefully easier to follow. First, let's see the model of using AI, it goes like this:

1. A human writes a prompt
2. AI writes a message
3. A human writes another prompt for summarization
4. AI writes a summary of the message
5. A human reads the summary

So, that would be `Human -> Prompt -> AI Text -> AI Text + Prompt -> Summarized Text -> Human`.

Without using AI, we can reduce it to:

1. A human writes a message
2. A human reads the message

Or, `Human -> Text -> Human`.

You might say "Even though there are fewer steps without AI, does that make it better?", and my argument here would be that when you have fewer steps, it's less probable that you will lose information.

### How do we lose information in communication?

Those arrows (`->`) are called channels, and every channel (except maybe theoretical ones) have a loss associated with it. Some examples of channels could be wires or a Wi-Fi signal used for digital communication, or air used for spoken communication. The way we usually lose information is because channels have some sort of noise, for example compare talking to someone in a quiet room versus a busy café. You will ask your talking partner to repeat themselves much less often in a quiet room.

So let's see where we could lose information in both models:

#### 1. `Human -> Prompt -> AI Text -> AI Text + Prompt -> Summarized Text -> Human`

* `Human -> Prompt`  - Based on the writer's ability, they convey the information to a prompt
* `Prompt -> AI Text`  - Based on the first AI's ability, it keeps the prompt's information in the text and adds noise
* `AI Text -> AI Text + Prompt` - Based on the reader's ability, they write a prompt that should minimize noise and extract maximum information
* `AI Text + Prompt -> Summarized Text`  - Depending on the second AI's ability, it removes noise, and extracts information
* `Summarized Text -> Human`  - Based on the reader's ability, they understand the information from the summarized text

#### 2. `Human -> Message -> Human`

* `Human -> Message` - Based on the writer's ability, they convey the information to a message
* `Message -> Human` - Based on the reader's ability, they understand the information from the message

So, as we can see, even if we use a super intelligent AI that works perfectly, the most we can achieve is conveying the same amount of information we would without using AI. But because we're not using AI that always works perfectly, most of the time we lose more information in the process of going from prompt to AI text to prompt to summary. The only thing we "gain" by using AI here is feeling more "productive", and wasting compute when it could be used for something better.

## Is it ever okay to use AI for writing messages?

In my opinion, not for writing the message directly. You might use AI to proofread your message, or change the tone, but not write for you. Although in my experience AI generated text is harder to read even if you only want to change the tone.

There are cases when you might use AI to come up with the answer, for example using AI to research something, and then writing the answer yourself including your opinions. This is also okay, but just forwarding the AI answer is never okay. If someone has asked you something, they need an answer from you, if they needed an answer from an AI, they would ask the AI themselves.

I think [this](https://dontpastetheai.com/) text explains this part much better than me and is also worth reading.

## And what about summarizing messages with AI?

Well, a summary almost by definition cannot contain all of the information in the original message. But if you're getting hit with hundreds of AI generated messages, I don't think you can handle them any other way than by using AI to summarize them. So, have this in mind too, when you choose to use AI to write a message, you're making a choice for the recipient as well - they have to use AI to read it, and at that point it might even be better to just send them the prompt you were going to send to the AI.
