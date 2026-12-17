# The Context Bible

From Course 3 (Claude Platform & Model Foundations), Dec 16, 2026:
context window, multiple threads, and the context meter.
Written for Muse, where I do this work, because that is where
the lesson became real.

## 1. One thread, one desk

Each thread is a desk with a fixed size: 350K tokens.
The desk starts loaded — system instructions, memory files,
goals, skills catalog — before the first message.
Every message, screenshot, file read, and tool result takes
space on the desk.
Compaction hits around 272K tokens: older conversation is
summarized into a shorter note so work can continue, but detail
compresses. Instructions from early in a long thread can lose
force. Context is a budget, and working memory has a cliff,
not a gradient.

## 2. Multiple threads, multiple desks

Each thread has its own 350K window and its own meter.
Main chat, FDE Path, AI 101 Content, AI Dictionary — none of
them share a window. What fills one does not crowd another.
A fresh thread starts with a fresh budget, which is why Project
side chats work: one workstream's context never pollutes
another's.

Live example, Dec 16, 2026, same minute, three desks:
- Project: FDE Path — ~193K / 350K, 55%, ~79K until compaction
- Main chat — ~146K / 350K, 42%, ~126K until compaction
- Project: AI 101 Content — ~102K / 350K, 29%, ~170K until compaction

Same starting load everywhere; different spend since.
The context meter in any thread reports that thread only.

## 3. What crosses threads

Threads do not automatically know what happened in each other.
A brief note about recent activity in other chats is not their
full contents.
Anything that must cross threads gets written down somewhere
shared: the Project folder (standing instructions, session
history), memory files.
Files are the bridge. Context is not.

## 4. Every worker gets its own desk

Subagents, the deep research agent, browser tasks, and
scheduled runs each start with their own context and hand back
a summary. Their reading does not fill the main thread's desk.
That isolation is also their limit: the deep researcher gets
only its mission — no memory, files, accounts, or sign-ins.

## 5. The rules

- Persist what matters to files before compaction decides what
  is important. Restart / summarize / persist.
- Start a thread by loading its standing context first, instead
  of re-pasting background.
- Restart when it drifts. A new thread in the same Project,
  folder loaded, beats pushing a saturated one. The folder
  carries forward; the thread does not need to.
- Heavy tool results are budget spend. A huge list or a full
  web page costs the same desk space as conversation.
- Read the meter by tokens until compaction, not percent:
  green over 40K, yellow 15–40K, red under 15K.

One line: context is per-thread working memory with a cliff;
files and memory are the continuity across threads.
