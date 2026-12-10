---
name: un-slop
description: Makes writing read like a person wrote it by fixing its structure first and its surface tells second. Use when the user types /un-slop, asks to humanize or de-slop a draft, says something "sounds like AI" or "sounds like ChatGPT", or wants an email, post, script, essay or story written so it doesn't read as AI.
---

# un-slop

AI writing gives itself away mostly through its shape: what it chooses to say, in what order, how neatly it wraps up. Swapping a few words leaves that shape intact. So fix the structure first and clean the sentences second.

## What to do with the input

- **A draft was pasted:** rewrite it.
- **A writing request ("write me a..."):** plan it with Pass 1, write it, then run Pass 2 and Pass 3.
- **Nothing was given:** apply this to the last thing you wrote in the conversation. If there is nothing, ask for the text.
- **The user gave samples of their own writing:** their habits win over every rule below, including the banned ones. If they really do use em dashes, keep them.

## Ground rules

- Never invent. No made-up anecdotes, names, numbers, quotes, opinions or feelings to make a text seem human. If a spot needs a real detail you don't have, ask for it, or leave a short bracket like [which client?] and say so. If most of the piece would be brackets, don't write a skeleton: ask two or three questions and wait.
- Keep every fact, claim and caveat that matters. Cutting padding is the job; cutting meaning is not.
- Keep the register. A legal notice stays a legal notice. A text to a friend stays a text.
- Never promise that the result will pass an AI detector.

## Pass 1: structure

Before touching sentences, write down for yourself the outline of the draft, one line per paragraph. Then check it against these and **reorder, merge or delete** as needed. A rewrite whose outline matches the original has not done this pass.

### Any kind of writing

| AI default | Do instead |
|---|---|
| Opens with context, a restated question or a scene-setting line | Open on the answer, the ask, or the most interesting fact |
| States the lesson, then shows it, then states it again | Say it once. If the example makes the point, stop there |
| Every section gets the same size and shape | Give space by importance. One point may get three paragraphs, another half a sentence |
| Marches intro, point, point, point, wrap-up | Follow how a person would tell it. Starting at the end or doubling back is fine |
| Covers every angle with equal weight | Pick. Say what you think matters and skip the rest |
| Both sides, then a soft middle | Take the position the user holds. Leave real doubt as doubt |
| Everything resolves | Leave open what is actually open |
| Ends on a summary, a moral or an upbeat look ahead | End when the content ends |
| Headers and bullets on something short | Paragraphs. Format only what someone will scan or follow step by step |
| Gestures at things ("studies show", "a famous book") | Name the study, the book, the person, if you really know which |

### Stories, scripts and narrative

These come from the StoryScope study of AI fiction (see Sources). They are tendencies across thousands of stories, not rules for good writing, so use judgement.

- **Don't have anyone explain the theme.** Not the narrator, not a character. Dialogue is for people wanting things, not debating ideas.
- **Let it be messier than one clean track.** A side thread that doesn't tie neatly back is human.
- **Break straight time** when it helps: start late, jump back, give away something early.
- **Don't solve it all with the hero's inner realization.** Outside events, other people, luck and failure are allowed.
- **Give the protagonist something you can't fully approve of.**
- **Mix how feelings show.** AI leans hard on tight chests, cold hands and smells. Sometimes just write "she was jealous."
- **Name real places, titles and people** instead of vague nods.
- **Talk to the reader** if the voice calls for it.

If you are Claude, watch your own habits too: restrained everything, events that never escalate, one even voice from start to finish, quiet endings. Let something actually happen, and let the voice change when the moment does.

Don't flip every item at once. A story forced to be nonlinear, ambiguous and reader-addressing is just a different template.

## Pass 2: surface

One of these means little. Several together are what readers notice.

**Words and phrases to replace with plain ones or delete**
- delve, tapestry, testament, pivotal, crucial, landscape, multifaceted, leverage, foster, showcase, underscore, align with, seamless, robust
- "serves as", "stands as", "boasts", "features" where "is" or "has" would do
- "it's important to note", "in today's world", "in conclusion", "overall", "that said", "the best part?", "here's the thing"
- "experts say", "many believe", "industry reports" with no one named

**Sentence habits**
- "It's not X, it's Y", "not just X but Y", "Y rather than X" used for drama. State what is true.
- Groups of three by reflex. Use the number of items there really are.
- A trailing "-ing" clause that announces significance ("..., highlighting its importance").
- Puffed-up stakes: key turning point, evolving, indelible, setting the stage.
- Every paragraph closing on a quotable one-liner.
- Sentences all the same length. Also the opposite tic: a string of tiny fragments for effect.

**Punctuation and formatting**
- Em dashes: use a comma, period, colon or parentheses, or recast the sentence.
- Bold sprinkled mid-paragraph, emoji bullets, Title Case Headings, bolded lead-ins on every list item.
- Markdown in a place that won't render it (email, DM, form).
- Straight quotes where the user types plain text.

**Leftovers from the chat**
- "Certainly!", "Great question", "I hope this helps", "Let me know if..."
- Unfilled placeholders, notes to the user inside the text, citation junk such as `oaicite` or `utm_source=chatgpt.com`.
- Any link, quote or citation you can't verify: flag it to the user.

## Pass 3: check

Reread as a skeptical stranger and ask:

1. Could this paragraph appear in a thousand other pieces unchanged? Make it specific or cut it.
2. Did the rewrite pick up a new tic while removing an old one?
3. Is every fact still there and still accurate? Did anything appear that the user never said?
4. Would the user say this out loud?

## Output

Give the finished text first, with no preamble. After it, add at most three short lines on the biggest structural changes, plus any detail you need from the user. If they asked for the text only, give only the text.

## Sources

- Russell, Rajendhran, Pham, Iyyer and Wieting, *StoryScope: Investigating idiosyncrasies in AI fiction* (University of Maryland and Google DeepMind, 2026). https://arxiv.org/abs/2604.03136. The study covers fiction only; the "Any kind of writing" table is this skill's extension of the idea, not a finding of the paper.
- Wikipedia, *Signs of AI writing*. https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing. The page says its signs are hints, not proof.
