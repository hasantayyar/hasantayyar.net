---
layout: post
title: "[EIL] Everything I Learned in September"
date: 2026-09-30 10:00:00
categories: EIL
---

## Louise Bryant and Mirrors of Moscow

I discovered Louise Bryant, an American journalist, communist activist and feminist who witnessed the Russian Revolution.

Her 1923 book *Mirrors of Moscow* contains personal portraits of Lenin, Trotsky, Kalinin, Alexandra Kollontai and several other political figures of the time. I was particularly interested in the chapter about Enver Pasha.

What makes the book interesting is that these are personal observations rather than historical accounts written decades later.

Bryant herself had a fascinating life. She travelled to Russia with her husband, journalist John Reed, in 1917. Reed died of typhus in Moscow in 1920. Their story was later turned into the 1981 film [Reds](https://www.imdb.com/title/tt0082979/).

She continued working as an international correspondent, also covering political developments in Turkey around the founding of the republic.

- [Mirrors of Moscow - PDF](https://mirtitles.org/2026/08/31/mirrors-of-moscow-by-louise-bryant/)
- [Read the book in HTML](https://www.marxists.org/archive/bryant/works/1923-mom/)
- [Reviving Louise Bryant](https://mronline.org/2025/08/22/reviving-louise-bryant/)
- [More about Louise Bryant](https://theleftberlin.com/louise-bryant-and-assata-shukar/)

## A Phone Booth in the Middle of Burning Man

A great little project by a Burning Man participant.

A functioning phone booth was installed in the middle of Black Rock City, Nevada. Anyone could call a friend or a loved one almost anywhere in the world for five minutes for free.

You could also call the booth yourself and potentially have a conversation with a random person passing by.

[playaphone.com](https://playaphone.com/)

## Xeno-canto

An enormous collection of wildlife sounds from all around the world. From hundreds of different species of grasshoppers to the most unusual owl sounds.

It is a collaborative project. Anyone can upload their own recordings, download existing ones or ask the community to identify an unfamiliar sound.

Also a great resource for experimental music and sound design.

[xeno-canto.org](https://xeno-canto.org/)

## PARRY - The Other Early Chatbot

I knew about ELIZA, the chatbot simulating a psychotherapist, but I didn't know about PARRY.

Developed by psychiatrist Kenneth Colby in the early 1970s, PARRY was designed to simulate a person with paranoid schizophrenia. Unlike ELIZA's relatively simple pattern matching, PARRY also attempted to model internal states such as fear, anger and mistrust.

Interesting how closely the early history of conversational AI was connected to psychiatry.

Even more interesting is that PARRY and ELIZA were made to talk to each other in 1972. A simulated patient talking to a simulated therapist.

- [PARRY source code](http://www.cs.cmu.edu/afs/cs/project/ai-repository/ai/areas/classics/parry/)
- [More exotic chatbots from the history of AI](https://techtrantor.com/1-2-a-step-back-on-the-history-of-conversational-ai/)

## InterCommunication Center in Japan

I discovered NTT's InterCommunication Center (ICC), an institution in Japan dedicated to the intersection of technology, science and art.

Their exhibition archives contain some fantastic projects, including WABOT-1, developed at Waseda University in 1973 and widely regarded as the first full-scale humanoid robot.

It could communicate in Japanese, perceive its surroundings, walk and manipulate objects. Quite impressive considering the year.

They still host interesting exhibitions today.

- [WABOT-1](https://www.ntticc.or.jp/en/feature/1999/ROBOT/Works/wabot_1_e.html)
- [Atom Car](https://www.ntticc.or.jp/en/feature/1999/ROBOT/Works/atom_car_e.html)
- [ICC](https://www.ntticc.or.jp/en/)

## SimH and WAITS

While trying to run the original PARRY chatbot, I discovered SimH, an open-source project simulating historically significant computer hardware.

I also came across WAITS, a heavily modified operating system for PDP-6 and PDP-10 mainframe computers, used at the Stanford Artificial Intelligence Laboratory from the mid-1960s until 1991.

There is something fascinating about being able to run decades-old software in its original computing environment on a modern laptop.

- [SimH](https://github.com/simh/simh)
- [WAITS](https://en.wikipedia.org/wiki/WAITS)

## What Actors Know About Emotions

I read an interesting thesis investigating the relationship between acting experience, emotional regulation and bodily awareness.

The study found that more acting experience was associated with greater interoceptive awareness (the ability to perceive what is happening inside your body). Interestingly, it didn't find significant improvements in conscious emotional regulation.

Experienced actors described creating the conditions for an emotion to emerge rather than trying to produce the emotion directly.

I find this idea applicable to many other things in life, including creativity, confidence, public speaking and leadership.

Instead of trying to control the state you want to be in, create the conditions from which that state is likely to emerge.

The study is exploratory and doesn't establish causality, but the idea deserves a separate blog post.

[Read the thesis](https://dash.harvard.edu/server/api/core/bitstreams/e5d9110b-2f61-44f4-8715-d524797bae35/content)

## /usr/bin/git Is Not Really Git

I learned that `/usr/bin/git` on **macOS** is actually a small Xcode tool shim rather than the Git binary itself.

Every invocation resolves the active developer directory and launches the actual Git executable.

Some interesting numbers from my measurements:

| Binary | Execution overhead |
|---|---:|
| Apple `/usr/bin/git` | ~17ms |
| Homebrew `/opt/homebrew/bin/git` | ~4ms |

Not a significant difference for a single command, but it accumulates when scripts invoke Git repeatedly.

Simply putting `/opt/homebrew/bin` first in `PATH` avoids this extra overhead when using Homebrew Git.

## 7 Billion Humans Statistics

I have been playing a programming/puzzle game on Steam occasionall, called *7 Billion Humans* by [tomorrowcorporation.com](https://tomorrowcorporation.com). I saw recently that they has a dedicated statistics page for all payers stats. It's like a leetcode dashboard. It shows how players perform for different programming challenges. Based on performance or line of code. There is no time to resolve metric yet.

[7 Billion Humans Statistics](https://tomorrowcorporation.com/7billionhumansStats/)


## Problem Solving with Markov Chains

I came across an interesting paper by Swedish mathematician Olle Häggström, published in 2007.

Markov chains are commonly used to model processes where the probability of the next state depends only on the current state.

The paper introduces a less obvious application: constructing an artificial Markov chain to solve a mathematical problem that doesn't necessarily involve any time-dependent process.

Interestingly, you don't even need to implement or simulate the chain. Its mathematical properties alone can help prove certain relationships in probability theory.

I like the broader idea of introducing an artificial process to understand an otherwise static and complicated problem.

[Problem solving is often a matter of cooking up an appropriate Markov chain](https://math.uchicago.edu/~shmuel/Network-course-readings/Markov_chain_tricks.pdf)