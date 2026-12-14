---
layout: post
title: "[EIL] Everything I Learned in October"
date: 2026-10-30 10:00:00
categories: EIL
---

## Best explanation video about Rule 30

Probably the best video explaining the beauty of Rule 30 I watched recently https://www.youtube.com/watch?v=HcGjCcLEgN4

> Rule 30 is an elementary [cellular automaton](https://en.wikipedia.org/wiki/Elementary_cellular_automaton) introduced by Stephen Wolfram in 1983.[2] Using [Wolfram's classification scheme](https://en.wikipedia.org/wiki/Cellular_automaton#Classification), Rule 30 is a Class III rule, displaying aperiodic, [chaotic behaviour](https://en.wikipedia.org/wiki/Chaos_theory ).

Stephen Wolfram and Wolfram Research announced a [$30,000 prize](https://www.rule30prize.org/) for solving three problems related to Rule 30:

- Does the center column always remain non-periodic?
- Do both cell colors occur equally often on average in the center column?
- Does computing the nth cell of the center column require at least O(n) computational effort?

I also learned that a train station in Cambridge was decorated with a Rule 30 pattern, which sparked some controversy among mathematicians because of an error in the pattern.

Read more:

- [Rule 30 on Wolfram MathWorld](https://mathworld.wolfram.com/Rule30.html)
- [Cambridge train station controversy](https://www.archdaily.com/872799/a-new-train-station-in-cambridge-has-sparked-controversy-among-mathematicians)

## Ramon Llull, Zā’irja and the Mechanization of Thought

I started reading David Link's *Scrambling T-R-U-T-H: Rotating Letters as a Material Form of Thought* while researching Ramon Llull's combinatorial machines. From there, I discovered the Zā’irja.

Zā’irja is essentially a medieval paper computational machine developed in the Islamic world. Ibn Khaldun describes it in his *Muqaddimah*, completed in 1377. It uses letters, numbers and systematic combinations to generate answers to questions.

There are interesting similarities between the Zā’irja and Llull's rotating paper discs, although the extent of direct influence is debated.

What makes this rabbit hole even more interesting is Gottfried Wilhelm Leibniz's interest in Llull's work. Leibniz envisioned a system in which human reasoning could be expressed through formal symbols and disagreements could be resolved through calculation.

His ideas included:

- **Characteristica Universalis:** A universal formal language to represent human knowledge.
- **Calculus Ratiocinator:** A system for performing logical deductions through calculation.
- **Binary arithmetic:** Representing and calculating numbers using only 0 and 1.

Quite fascinating how far back the idea of mechanizing human thought goes.

- [Scrambling T-R-U-T-H by David Link (PDF)](https://web.archive.org/web/20200125104105/http://www.alpha60.de/research/scrambling_truth/DavidLink_ScramblingTruth2010_100dpi.pdf)
- [Ramon Llull](https://plato.stanford.edu/entries/llull/)
- [Zā’irja](https://en.wikipedia.org/wiki/Zairja)

## Bytebeat

Bytebeat is a technique for generating music using extremely short mathematical expressions. A continuously increasing variable `t` represents time, and the expression calculates the value of each audio sample.

Something as short as this can produce a surprisingly good melody:

```javascript
(t>>9^(t>>9)-1^1)%13*t
```

Many of these compositions remind me of the old crack intros. I always found those tiny animations and electronic melodies quite impressive, especially considering how little space they occupied.

I also created an account to experiment with my own compositions.

- [Dollchan Bytebeat](https://dollchan.net/bytebeat/)
- [Bytebeat Cloud](https://www.bytebeat.cloud/)
- [My Bytebeat experiments](https://www.bytebeat.cloud/u/hasantayyar)
- [Algorithmic symphonies from one line of code](https://countercomplex.blogspot.com/2011/10/algorithmic-symphonies-from-one-line-of.html)
- [A great Bytebeat explanation](https://x.com/vvolhejn/status/2107473079353909493)

## Some New Unicode Characters

I discovered that Unicode contains thousands of ancient cuneiform characters, including numbers and punctuation.

Some of my favorites:

- 𒐫
- 𒀱
- 𒃲
- 𒁾
- 𒊬

My attempt at translating "Staff Engineer" into cuneiform:

**𒃲 𒁾𒊬**

Probably closer to a senior scribe, but good enough for me.

- [Cuneiform Unicode chart](https://unicode.org/Public/18.0.0/charts/PDF/U12000.pdf)
- [Hittite cuneiform](https://en.wikipedia.org/wiki/Hittite_cuneiform)
- [𒀱 on Wiktionary](https://en.wiktionary.org/wiki/%F0%92%80%B1)

## Indra OCR

Probably the best OCR tool I have used so far.

Indra is a surprisingly small OCR model with around one million parameters. Its developers claim it is 15 times faster than Tesseract on CPU while also being more accurate.

In my experiments, it was fast and worked surprisingly well with handwritten text. It also converts PDFs into nicely formatted Markdown.

One thing to pay attention to is the licensing. The code is Apache 2.0 licensed, but the model weights have a modified OpenRAIL-M license with commercial usage restrictions.

[Indra OCR on Hugging Face](https://huggingface.co/datalab-to/indra-ocr)

## A Language Model That Lives in 1930

Talkie is a 13-billion-parameter language model trained on texts published before 1931.

Rather than asking a modern language model to pretend it lives in the past, the researchers actually restricted its training material to historical texts.

What interests me is not necessarily its knowledge of history, but how it reproduces the language, cultural assumptions and values of that period.

An interesting experiment in creating a language model with a historically restricted worldview. Obviously, its answers should not be mistaken for authentic historical testimony.

[Talkie](https://talkie-lm.com/chat)