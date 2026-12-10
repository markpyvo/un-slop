# /un-slop

A Claude skill that makes writing sound like a person. It rewrites the **structure** first, then strips the classic tells like em dashes and "it's not X, it's Y".

## Install

**Claude app (web or desktop):** download [un-slop.zip](https://raw.githubusercontent.com/markpyvo/un-slop/main/un-slop.zip), then go to **Customize → Skills** and upload it.

**Claude Code:**

```bash
git clone https://github.com/markpyvo/un-slop.git ~/.claude/skills/un-slop
```

## Use

```
/un-slop write me an email asking my landlord to fix the heat
```

```
/un-slop <paste your draft>
```

Paste a few things you've written yourself along with it and it will match your voice.

## Where it comes from

- [StoryScope](https://arxiv.org/abs/2604.03136) (University of Maryland and Google DeepMind, 2026): across 61,608 stories, a model looking only at narrative features (plot, character, time and so on, no style) told human from AI writing with a 93.2% macro-F1 score.
- Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).

The study looked at fiction. Applying its idea to emails and posts is this skill's own call.

## What it won't do

It won't make up stories or details to sound human, and it doesn't guarantee any score on an AI detector.
