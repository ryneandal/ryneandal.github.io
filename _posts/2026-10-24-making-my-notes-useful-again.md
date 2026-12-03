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

My morning journal is a personal standup, but getting three boys ready for school tends to take priority over sitting down at a keyboard. An Apple Shortcut lets me dictate my answers while I'm getting a child dressed or cleaning up breakfast. By the time I get back to my desk, I want today's note to be there with the things I meant to pick up again.

I keep my journal, project notes and drafts in Obsidian. During [burnout](https://ryneandal.github.io/2025/11/06/when-productivity-becomes-punishment), I could write down a follow-up in the right project file and forget about it anyway. Finding that follow-up the next morning still depended on which file I remembered to open.

I suffered a traumatic brain injury in a rollover car accident in high school, and my memory hasn't been dependable since. My wife has dealt with that since we met in 2008. It still upsets her sometimes when I forget something she's told me. I already had good reason to keep extensive notes, which is why [Tiago Forte's Second Brain](https://fortelabs.com/blog/the-story-behind-basb/) appealed to me.

I wanted to open one note and find the tasks I'd left in project files and the drafts I'd meant to review. Dictating the journal gives me a chance to think about what I want to do today. I can do that later and still have the list when I sit down.

## What runs where

n8n runs the morning jobs and gets active tasks from Super Productivity, my task manager. Vault-AI is the service those jobs call to read and write the Markdown in my Obsidian vault.

I keep direct filesystem access out of the agent's toolset, especially when it works with sensitive notes or work I'd have trouble replacing. I expose specific operations through narrow MCP tools or explicit REST endpoints. Vault-AI validates the inputs and decides which files an operation may read or change. A tag change requires a reviewed plan, and there's no general delete operation. If I need something the service doesn't expose, I do it myself or add a new operation.

## The note that's there in the morning

Originally, getting a task list in my daily note meant finishing the journal interview and approving the whole thing. I wanted the list there at six, including on mornings when I never got around to the interview. I gave the scheduled job standing permission to create a missing daily note from a fixed template.

n8n runs the job at 06:00, Europe/Madrid. If my Mac is asleep, the workflow doesn't backfill the missed note when it wakes. n8n sends the task snapshot with `dry_run` set to false. Omitting that flag gives a preview. Vault-AI chooses the filename using the date in Madrid and fills in the static template without a model call. The endpoint rejects a caller-supplied path or block of Markdown. The template leaves room below the snapshots for my own commitments and work log.

On September 29, a manual run created the note with ten work-review items. The vault scan found zero matching `#task` lines in the notes it covered. Super Productivity was a separate question. Its adapter returned `desktop_unavailable`, so the desktop task count was unknown. The note says there are no open desktop tasks only when Super Productivity returns an empty list. I could still follow the work-review links and check the desktop tasks once the app was available.

In the sample note below, “Pick up shelf brackets” carries its Super Productivity task ID and any due date from the app. That's where I check it off. “Check the shelf measurements” comes from an unchecked `#task` in the workbench project note. The Markdown links to the source file and lists the checkbox's line number beside the link. There's no verified link between a vault checkbox and a task in Super Productivity, so daily preparation keeps both records even when their descriptions look alike.

![A Super Productivity task and a vault task with a link to its project note]({{ '/assets/img/making-my-notes-useful-again/daily-note-task-snapshots.png' | relative_url }})

*The path under “Check the shelf measurements” identifies the project note that contains the checkbox.*

The work-review section uses the frontmatter in my project and writing notes. Each entry links back to the file and shows which field put it on the list. A future `review_on` defers a draft unless it also has an overdue deadline or one in the next seven days. To judge how long something's been sitting, the scan looks for `last_progress`, then `updated`. It falls back to the file's modification time and labels that as weak evidence. Sync can touch a draft I haven't worked on in weeks.

The existence check at the start of the run only tells Vault-AI whether the filename was free at that moment. Obsidian can create today's note during the scan. To publish without overwriting it, Vault-AI writes and calls `fsync` on a temporary file in the destination directory, then publishes it with a hard link. The link fails if that name is taken, even by an empty file. Subsequent runs skip the existing file, so a retry won't refresh the morning snapshot.

## Dictating the morning journal

The Shortcut sends the interview to n8n as one batch of text. Once I have a capture receipt, I can put the phone down.

Vault-AI commits the interview to a private SQLite database outside the vault before n8n returns the receipt to my phone. Staging the answers in an Obsidian note would have given the capture step permission to write into my vault before I'd reviewed anything. n8n can ask Vault-AI for pending captures later. The phone doesn't have to wait for model inference.

The capture endpoint is idempotent. Vault-AI looks up the submission ID for the configured device and compares a SHA-256 hash of the canonical JSON, including the answers and submission metadata. In a September 6 test using a synthetic interview, an identical retry returned the same `202` receipt. Changing the content under the same ID returned `409 Conflict`. The test left one proposal waiting for approval and no file at the journal destination. With a receipt in hand, the next places I'd check for a missing entry are the n8n morning worker and the Approval Inbox.

When n8n picks up the interview, Vault-AI asks Switchyard for the `journal-reflection` route. Switchyard sends the request to Ollama on my Mac, so I can change the model alias without editing the journal workflow. Each suggested action has to identify a question and quote text that occurs in that question's answer. The journal route has no cloud fallback. On a timeout or failed validation, Vault-AI can still prepare my answers for review with the interpretation marked unavailable.

In the sample below, the proposed first action is to measure the gap above the workbench. The answer says the shelf is for the weekend and measuring comes before looking for brackets. The `today` link lets me read the whole answer and decide whether measuring belongs on today's list. The lookup verifies the quote's provenance. Timing is still a judgment I have to make. The suggestion has no Super Productivity task ID or checkbox.

![A proposed first action links to the original journal answer about measuring the workbench.]({{ '/assets/img/making-my-notes-useful-again/journal-answer-link.png' | relative_url }})

*The link beside the suggested first action opens the original answer in the sample note.*

The Approval Inbox shows the note as it stood when Vault-AI prepared the proposal, alongside the exact Markdown it wants to write. My answers appear separately from the model's interpretation. An untouched copy of the static template can be replaced. A note that already contains the six o'clock briefing keeps it, along with anything I've written. The journal can include a later task snapshot of its own. Completing a task between the two runs can leave it on the six o'clock list alone. Both lists keep the state their source reported at the time.

Approving the proposal authorizes that version of the edit. The n8n dispatcher uses a separate credential to submit the exact plan. At apply time Vault-AI checks the recorded hash or expected absence of the note and reads the destination once more before the atomic write. An edit it detects stops the write. Obsidian can still save the file between that last check and the replacement.

If I've approved a journal change and can't find it in the note, I can look up the operation in Vault-AI's append-only audit log. Its OpenTelemetry records include the actor and outcome, even for denied requests, and leave out note contents and prompts. Where trace IDs are available, I can match the event to activity elsewhere in the stack. For workflows that support replay or rollback, I can use that trail with the saved plans and receipts to decide what to retry or restore.

## Going back to the source

I often remember the problem I was working on and have no idea what I called the note. I use [Miyo](https://www.miyo.md/) to search by subject. [Claudian](https://community.obsidian.md/plugins/realclaudian), an assistant inside Obsidian, lets me work through the material with the relevant files at hand. Before I rely on a retrieved paragraph, I read around it to see whether I'd settled the question or written it down to investigate later. If I've learned something since, that's the file I update.

I also save recipe articles in the vault. A separate workflow uses structured recipe data or model-assisted extraction to prepare a cooking note I can check against the article. Saving the note to Obsidian and sending it to Mealie, my recipe manager, each require their own approval.

I haven't measured whether this saves me time once I include the work of building it and reviewing the proposals. Journal proposals can still pile up in the Approval Inbox. The part that helps now is having the link to a draft that's due for review in the note I'm already opening.
