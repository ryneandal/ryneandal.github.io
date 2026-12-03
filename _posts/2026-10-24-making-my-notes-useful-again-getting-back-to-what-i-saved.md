---
layout: post
title: "Making My Notes Useful Again, Part One"
subtitle: "Getting Back to What I Saved"
date: 2026-10-24
author: Ryne Andal
published: true
series: "Making My Notes Useful Again"
series_part: 1
categories:
  - ai
  - automation
  - productivity
  - personal
tags:
  - obsidian
  - local-ai
  - n8n
  - karakeep
  - knowledge-management
  - burnout
excerpt: >
  I wanted my follow-ups waiting in my daily note and the articles I'd saved to be there when I needed them. That meant separating my morning briefing from journal review and figuring out why seven Karakeep bookmarks never made it into Obsidian.
---

My morning journal is a personal standup, but getting three boys ready for school tends to take priority over sitting down at a keyboard. An Apple Shortcut lets me dictate my answers while I'm getting a child dressed or cleaning up breakfast. By the time I get back to my desk, I want today's note to be there with the things I meant to pick up again.

I keep my journal, project notes and drafts in Obsidian. During [burnout](https://ryneandal.github.io/2025/11/06/when-productivity-becomes-punishment), I could write down a follow-up in the right project file and forget about it anyway. Finding that follow-up the next morning still depended on which file I remembered to open.

I suffered a traumatic brain injury in a rollover car accident in high school, and my memory hasn't been dependable since. My wife has dealt with that since we met in 2008. It still upsets her sometimes when I forget something she's told me. I already had good reason to keep extensive notes, which is why [Tiago Forte's Second Brain](https://fortelabs.com/blog/the-story-behind-basb/) appealed to me.

I wanted to open one note and find the tasks I'd left in project files and the drafts I'd meant to review. Dictating the journal gives me a chance to think about what I want to do today. I can do that later and still have the list when I sit down.

## The note that's there in the morning

Originally, getting a task list in my daily note meant finishing the journal interview and approving the whole thing. I wanted the list there at six, including on mornings when I never got around to the interview. I gave the scheduled n8n job standing permission to create a missing daily note from a fixed template.

At 06:00, Europe/Madrid, n8n gathers active tasks from Super Productivity, my task manager. Vault-AI, the service that reads and writes Markdown in my Obsidian vault, chooses today's filename and fills in the briefing without calling a model. It skips an existing note, even an empty one. If my Mac is asleep, the workflow doesn't backfill the missed run when it wakes.

On September 29, a manual run created the note with ten work-review items. The vault scan found zero matching `#task` lines in the notes it covered. Super Productivity was a separate question. Its adapter returned `desktop_unavailable`, so the desktop task count was unknown. The note says there are no open desktop tasks only when Super Productivity returns an empty list. I could still follow the work-review links and check the desktop tasks once the app was available.

In the sample note below, “Pick up shelf brackets” carries its Super Productivity task ID and any due date from the app. That's where I check it off. “Check the shelf measurements” comes from an unchecked `#task` in the workbench project note. The Markdown links to the source file and lists the checkbox's line number beside the link. There's no verified link between a vault checkbox and a task in Super Productivity, so daily preparation keeps both records even when their descriptions look alike.

![A Super Productivity task and a vault task with a link to its project note]({{ '/assets/img/making-my-notes-useful-again/daily-note-task-snapshots.png' | relative_url }})

*The path under “Check the shelf measurements” identifies the project note that contains the checkbox.*

The work-review section uses the frontmatter in my project and writing notes. Each entry links back to the file and shows which field put it on the list. When the scan has to fall back to a file's modification time, it labels that as weak evidence. Sync can touch a draft I haven't worked on in weeks.

## Dictating the morning journal

The Shortcut sends the interview to n8n as one batch of text. Vault-AI saves it in a private SQLite database outside the vault before n8n returns the capture receipt. Once I have the receipt, I can put the phone down. The phone doesn't have to wait for model inference or for me to approve a note.

When n8n picks up the interview, Vault-AI asks for an interpretation via Switchyard, the router in front of my local models. Each suggested action has to identify a question and quote text that occurs in that question's answer. On a timeout or failed validation, Vault-AI can still prepare my answers for review with the interpretation marked unavailable.

In the sample below, the proposed first action is to measure the gap above the workbench. The answer says the shelf is for the weekend and measuring comes before looking for brackets. The `today` link lets me read the whole answer and decide whether measuring belongs on today's list.

![A proposed first action links to the original journal answer about measuring the workbench.]({{ '/assets/img/making-my-notes-useful-again/journal-answer-link.png' | relative_url }})

*The link beside the suggested first action opens the original answer in the sample note.*

The Approval Inbox shows the note as it stood when Vault-AI prepared the proposal, alongside the exact Markdown it wants to write. My answers appear separately from the model's interpretation. Vault-AI can replace a blank template stub if it matches the date-filled template byte for byte. If the scheduled job has already filled in the briefing, the proposal keeps it along with anything I've written.

The agent calls specific Vault-AI operations through MCP tools or REST endpoints. It has no direct filesystem access. Approving a journal proposal authorizes that version of the edit, and Vault-AI checks the expected file state before applying it. If I've approved a journal change and can't find it in the note, I check the n8n worker and Vault-AI's audit log.

## Where seven bookmarks went

The morning note gives me a way back to work I'd left in another file. I wanted the same thing when I returned to something I'd read. I save a passage or the whole article in Obsidian so I have somewhere to write down what I took from it. When I compared my Karakeep bookmarks with their Markdown copies, I found seven missing notes.

I still recommend [Readwise's Reader app](https://readwise.io/read). It was easy to use and worked reliably for me. If I'm going to spend years building a reading archive, I want to be able to get at the articles and highlights myself. I moved to a self-hosted [Karakeep](https://karakeep.com/) setup, where I kept article capture, RSS, highlights, and search, and added newsletter support to my fork. I miss Reader's side-by-side video and transcript view, EPUB reading, and text-to-speech.

Each missing bookmark had the same date and truncated title as an existing filename. I patched the plugin to check the existing note's `bookmark_id`. If it belongs to a different bookmark, the plugin tries a filename with the incoming ID appended. If that path belongs to another bookmark too, the plugin leaves it alone.

Comparing IDs fixed the collisions. The other problem was in the Markdown itself. The plugin wrapped titles containing double quotes in single quotes. If the title also contained an apostrophe, the plugin needed to double it. The malformed YAML kept Vault-AI from preparing metadata changes for those notes.

**November 11 follow-up.** An inventory of 6,829 files found twelve malformed title lines. The repair added sixteen apostrophes across those lines. The bookmark IDs, URLs, and everything below the frontmatter stayed byte-for-byte identical. The fix went onto disk that day. Obsidian was still running and would load it at the next restart. With existing-file updates disabled, the twelve copies in the vault needed a separate repair.

The plugin imports my highlights when it creates a file. I turned off updates to existing files so the sync preserves my annotations. That means a highlight I add in Karakeep after the initial import stays there until I copy it over from the source.

![Karakeep Sync configuration with highlights enabled, archived bookmarks included, and existing-file updates disabled]({{ '/assets/img/making-my-notes-useful-again/karakeep-sync-settings.png' | relative_url }})

*The plugin checks for new bookmarks every 60 minutes while Obsidian is running.*

For a supported video bookmark, I use the transcript or captions when they're available and fall back to local transcription with Whisper. I can check the analysis against a transcript excerpt before approving a separate note in Obsidian.

## Getting newsletters into the archive

I give each newsletter a subscription in Karakeep and a label in Gmail. n8n uses that label to choose the subscription and sends the supported text and HTML with the original Message-ID. It adds Gmail's `Processed` label only after Karakeep returns a delivery ID. That means Karakeep accepted the issue durably. The worker may still be waiting to save it as a link to the web edition or as a text bookmark. The same Obsidian plugin picks up those bookmarks.

![Two sample HTTP 202 replies take different n8n branches. A delivery ID selects Label Processed. A response without a delivery ID selects Label Error.]({{ '/assets/img/making-my-notes-useful-again/newsletter-receipt-branches.png' | relative_url }})

*Both fixtures return HTTP 202. Only the response with a delivery ID passes the workflow's receipt check.*

If Gmail shows `Processed` and I can't find the bookmark, I check the subscription's Deliveries view for the worker result. An `Error` label sends me back to the routing or submission step. In an isolated September test, two sample issues submitted twice each produced two bookmarks, one link and one text. The delivery IDs stayed the same on replay.

## Opening the note again

When I remember the problem I was working on and have no idea what I called the note, I use [Miyo](https://www.miyo.md/) to search by subject. Before I rely on a retrieved paragraph, I read around it to see whether I'd settled the question or written it down to investigate later.

I haven't measured whether this saves me time once I include the work of building it and reviewing the proposals. What helps now is that the daily note links to the draft I meant to review. When I need something I read, the Markdown copy gives me the passage and enough of the article to see why I saved it.
