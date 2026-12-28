---
name: interview
description: Ask the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'interview' or 'interviewing' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree interactively in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Present all frontier questions together in one interactive dialog, with one question per tab. Give each question a short numbered header, a clear prompt, and relevant answer choices; identify your recommended choice and allow a free-form answer. Wait for the user's answers before proceeding.

Request the final confirmation interactively too. If an interactive dialog is unavailable, tell the user and wait for guidance. If the user dismisses the dialog, stop the interview.

After each round, update the tree from the answers: settled decisions push the frontier outward and unblock dependent questions. Recompute the frontier and ask the next round. Defer questions that depend on decisions still unsettled, including decisions asked about in the current round.

Finding _facts_ is your job, never the user's. When a question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. A running exploration is an unsettled prerequisite: defer questions that depend on it, but ask the rest of the frontier. The _decisions_ are the user's: present them in the round and wait for their answers.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
