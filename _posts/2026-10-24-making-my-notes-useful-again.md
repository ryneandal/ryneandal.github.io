---
layout: post
title: "Making My Notes Useful Again, Part One"
date: 2026-10-24
author: Ryne Andal
categories:
  - ai
  - automation
  - productivity
  - personal
tags:
  - obsidian
  - local-ai
  - n8n
  - knowledge-management
  - burnout
excerpt: >
  My notes stopped helping when keeping them up to date became another thing
  I couldn't manage. I've been using local AI and n8n to reduce that overhead.
description: >
  How I'm using local AI and n8n with Obsidian to reduce the work of maintaining
  my notes and make them useful again after burnout.
canonical_url: https://ryneandal.github.io/2026/10/24/making-my-notes-useful-again
permalink: /2026/10/24/making-my-notes-useful-again
published: true
---

I keep my journal, project notes and drafts in Obsidian. During [burnout](https://ryneandal.github.io/2025/11/06/when-productivity-becomes-punishment), I could write down a follow-up in the right project file and forget about it anyway. Finding that follow-up the next morning still depended on which file I remembered to open.

I suffered a traumatic brain injury in a rollover car accident in high school, and my memory hasn't been dependable since. My wife has dealt with that since we met in 2008. It still upsets her sometimes when I forget something she's told me. I already had good reason to keep extensive notes, which is why [Tiago Forte's Second Brain](https://fortelabs.com/blog/the-story-behind-basb/) appealed to me.

What I wanted, especially after a rough week, was to open today's note and find the tasks I'd left in project files and the drafts I'd meant to review. Vault-AI can gather the tasks and review dates from what's already in the vault. My dictated journal adds a separate question about what I want to do today.

## What runs where

n8n handles scheduling. Its morning workflows read active tasks through an adapter for Super Productivity, my task manager, and call Vault-AI to prepare my notes.

Vault-AI is the service I put between those workflows and the Markdown files in my Obsidian vault. I use it to gather tasks and review dates, turn my dictated answers into a journal proposal, and prepare new notes from saved material. When a job needs a model, Vault-AI asks Switchyard for a named route. Switchyard directs the request to Ollama on my Mac. Keeping the model name in the routing configuration means I can change it without editing the journal workflow.

The value for me is that I can give an agent useful work to do with my notes while keeping tight control over what it can read, create, update or remove through Vault-AI. A comparison, for example, starts with the notes I've selected. Vault-AI reads those paths within the vault and limits how much text it sends. The model gets the selected text and a request for structured output. It has no filesystem tools in that call.

Writes have their own rules. A recipe plan can create a note at a specific path if the filename is free. A tag proposal can update frontmatter, and filing a note can require an approved move. The plan format offers no general delete operation. For reviewed changes I see the proposed edit before it touches the note. The n8n dispatcher uses a separate credential to submit the exact approved plan, and Vault-AI checks the file versions the plan depends on before writing. If I've edited one of those files since review, Vault-AI can reject the stale plan and I'll need a fresh one.

For notes that contain sensitive information or work I'd have trouble replacing, I want the agent to have only the access it needs for the job. Keeping direct filesystem access out of the agent's toolset makes Vault-AI the security boundary for that workflow. It limits which notes can become model input and which files a mistaken request can change.

For sensitive operations, I prefer a narrow MCP tool or an explicit REST endpoint that calls a specific, deterministic code path. A tag-change request gets a defined input schema. The service validates the target and requires approval before applying the change, whichever interface the agent uses. An agent with its own filesystem access could bypass those checks, so the boundary depends on how I configure the agent as well.

Vault-AI records every agent action it handles in an append-only audit log using OpenTelemetry (OTel) records. The log captures who asked, what operation ran, and how it ended, including denied requests. It leaves out note contents and prompts. Where trace IDs are available, I can match the vault event to telemetry from other services. An agent that reads files directly needs its own audit instrumentation to be visible in that trail.

That gives me a way to trace an action across the stack, from the request through approval to the write. For recovery, I can use the audit trail alongside saved plans and receipts. Those records can tell me whether an exact retry will replay the earlier result, and help me decide what to restore where the workflow supports rollback.

Keeping the agent behind that boundary costs me some flexibility. A job that falls outside the available operations takes a new workflow or a manual edit, and pending approvals still take time to review.

Originally, getting a task list in my daily note meant finishing the journal interview and approving the whole thing. I wanted the list there at six, including on mornings when I never got around to the interview. I gave the scheduled job standing permission to create a missing daily note from a fixed template. The journal worker can propose an addition based on my answers, which I review in the Approval Inbox.

## The note that's there in the morning

n8n runs the job at 06:00, Europe/Madrid. If my Mac is asleep, the workflow doesn't backfill the missed note when it wakes. n8n sends the task snapshot with `dry_run` set to false. Omitting that flag gives a preview. Vault-AI chooses the filename using the date in Madrid and fills in the static template without a model call. The endpoint rejects a caller-supplied path or block of Markdown. The template leaves room below the snapshots for my own commitments and work log.

On September 29, a manual run created the note with ten work-review items. The vault scan found zero matching `#task` lines in the notes it covered. The Super Productivity adapter returned `desktop_unavailable`, so the desktop task count was unknown. When Super Productivity returns an empty task list, the note says there are no open tasks. I could still follow the work-review links that day. For current tasks, I check Super Productivity when it's available.

In the sample note below, “Pick up shelf brackets” carries its Super Productivity task ID and any due date from the app. That's where I check it off. “Check the shelf measurements” comes from an unchecked `#task` in the workbench project note. The Markdown links to the source file and lists the checkbox's line number beside the link. There's no verified link between a vault checkbox and a task in Super Productivity, so daily preparation keeps both records even when their descriptions look alike.

![A Super Productivity task and a vault task with a link to its project note]({{ '/assets/img/making-my-notes-useful-again/daily-note-task-snapshots.png' | relative_url }})

*The path under “Check the shelf measurements” identifies the project note that contains the checkbox.*

The work-review section uses the frontmatter in my project and writing notes. Each entry links back to the file and shows which field put it on the list. A future `review_on` defers a draft unless it also has an overdue deadline or one in the next seven days. To judge how long something's been sitting, the scan looks for `last_progress`, then `updated`. It falls back to the file's modification time and labels that as weak evidence. Sync can touch a draft I haven't worked on in weeks.

The existence check at the start of the run only tells Vault-AI whether the filename was free at that moment. Obsidian can create today's note during the scan. To publish without overwriting it, Vault-AI writes and calls `fsync` on a temporary file in the destination directory, then publishes it with a hard link. The link fails if that name is taken, even by an empty file. Subsequent runs skip the existing file, so a retry won't refresh the morning snapshot.

## Dictating the morning journal

My morning journal is a personal standup, but getting three boys ready for school tends to take priority over sitting down at a keyboard. An Apple Shortcut lets me dictate my answers while I'm getting a child dressed or cleaning up breakfast. The Shortcut sends the interview to n8n as one batch of text. Once I have a capture receipt, I can put the phone down.

Vault-AI commits the interview to a private SQLite database outside the vault before n8n returns the receipt to my phone. Staging the answers in an Obsidian note would have given the capture step permission to write into my vault before I'd reviewed anything. n8n can ask Vault-AI for pending captures later. The phone doesn't have to wait for model inference.

The capture endpoint is idempotent. Vault-AI looks up the submission ID for the configured device and compares a SHA-256 hash of the canonical JSON, including the answers and submission metadata. In a September 6 test using a synthetic interview, an identical retry returned the same `202` receipt. Changing the content under the same ID returned `409 Conflict`. The test left one proposal waiting for approval and no file at the journal destination. With a receipt in hand, the next places I'd check for a missing entry are the n8n morning worker and the Approval Inbox.

When n8n picks up the interview, Vault-AI requests an interpretation through the `journal-reflection` route. Each suggested action has to identify a question and quote text from its answer. Vault-AI checks for that exact text in the answer to that question. A quote found only in another answer fails validation. The journal route has no cloud fallback. On a timeout or failed validation, Vault-AI can still prepare my answers for review with the interpretation marked unavailable.

In the sample below, the proposed first action is to measure the gap above the workbench. The answer says the shelf is for the weekend and measuring comes before looking for brackets. The `today` link lets me read the whole answer and decide whether measuring belongs on today's list. The lookup verifies the quote's provenance. Timing is still a judgment I have to make. The suggestion has no Super Productivity task ID or checkbox.

![A proposed first action links to the original journal answer about measuring the workbench.]({{ '/assets/img/making-my-notes-useful-again/journal-answer-link.png' | relative_url }})

*The link beside the suggested first action opens the original answer in the sample note.*

The Approval Inbox shows the note as it stood when Vault-AI prepared the proposal, alongside the exact Markdown it wants to write. My answers appear separately from the model's interpretation. An untouched copy of the static template can be replaced. A note that already contains the six o'clock briefing keeps it, along with anything I've written. The journal can include a later task snapshot of its own. Completing a task between the two runs can leave it on the six o'clock list alone. Both lists keep the state their source reported at the time.

Approving the proposal authorizes that version of the edit. Vault-AI uses optimistic concurrency control here. The plan records the hash of the existing note, or that there was no file. At apply time Vault-AI checks that precondition and reads the destination once more before the atomic write. An edit it detects stops the write. Obsidian can still save the file between that last check and the replacement.

## Going back to the source

I often remember the problem I was working on and have no idea what I called the note. I use [Miyo](https://www.miyo.md/) to search by subject. [Claudian](https://community.obsidian.md/plugins/realclaudian), an assistant inside Obsidian, lets me work through the material with the relevant files at hand. Before I rely on a retrieved paragraph, I read around it to see whether I'd settled the question or written it down to investigate later. If I've learned something since, that's the file I update.

I also save recipe articles in the vault. A separate workflow uses structured recipe data or model-assisted extraction to prepare a cooking note I can check against the article. Saving the note to Obsidian and sending it to Mealie, my recipe manager, each require their own approval.

I haven't measured whether this saves me time once I include the work of building it and reviewing the proposals. Journal proposals can still pile up in the Approval Inbox. The part that helps now is having the link to a draft that's due for review in the note I'm already opening.
