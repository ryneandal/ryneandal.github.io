---
layout: post
title: "Making My Notes Useful Again, Part Two"
date: 2026-12-02
author: Ryne Andal
published: true
categories:
  - ai
  - automation
  - productivity
  - personal
tags:
  - obsidian
  - karakeep
  - tailscale
  - switchyard
  - n8n
excerpt: >
  Readwise Reader worked well for me, but I wanted to host my reading archive
  myself. Moving to Karakeep has meant deciding which gaps to fill and how to
  get the material I want to keep into Obsidian.
---

When an article has something I want to use later, I save a passage or the whole article in Obsidian. I still can't recommend [Readwise's Reader app](https://readwise.io/read) enough. I like the interface, it was easy to use, and it worked reliably for me. I moved to [Karakeep](https://karakeep.com/) because I wanted to host my reading archive and control its data.

Karakeep gave me article capture, RSS, highlights, and search. I added newsletter support to my fork and set up local transcription for videos and podcasts. I still give up Reader's side-by-side video and transcript view, EPUB reading, and text-to-speech. My setup also lacks Readwise's ebook-highlight integrations and daily spaced-repetition reviews.

In [the first post](https://ryneandal.github.io/2026/10/24/making-my-notes-useful-again), I wrote about opening my daily note and finding the things I'd meant to follow up on. I wanted the same thing when I went back to something I'd read. When I compared the bookmarks in Karakeep with their Markdown copies, I found seven missing notes.

## Copying a source into Obsidian

I read in Karakeep. The Markdown copy gives me somewhere to cite a passage and explain what I took from it, with the surrounding article available when I return to it. The plugin checks the archive once an hour while Obsidian is running and includes bookmarks I've already archived. I can also run **Sync Now**.

Each missing bookmark had the same date and truncated title as an existing filename. I patched the plugin to check the existing note's `bookmark_id`. If it belongs to a different bookmark, the plugin tries a filename with the incoming ID appended. If that path belongs to another bookmark too, the plugin leaves it alone.

Comparing IDs fixed the collisions. The other problem was in the Markdown itself. The plugin wrapped titles containing double quotes in single quotes. If the title also contained an apostrophe, the plugin needed to double it. The malformed YAML kept Vault-AI from preparing metadata changes for those notes.

On November 11, an inventory of 6,829 files found twelve malformed title lines. The repair added sixteen apostrophes across those lines. The bookmark IDs, URLs, and everything below the frontmatter stayed byte-for-byte identical. The plugin fix was installed that day for the next normal Obsidian restart. With existing-file updates disabled, the twelve copies in the vault needed a separate repair.

The plugin imports my highlights when it creates a file. I turned off updates to existing files so the sync preserves my annotations. That means a highlight I add in Karakeep after the initial import stays there until I copy it over from the source.

![Karakeep Sync configuration with highlights enabled, archived bookmarks included, and existing-file updates disabled]({{ '/assets/img/making-my-notes-useful-again/karakeep-sync-settings.png' | relative_url }})

*The plugin checks for new bookmarks every 60 minutes while Obsidian is running.*

Karakeep is the source of truth for the bookmark, highlights, and reading state. The Obsidian copy holds my annotations. A reviewed classification can change its frontmatter while preserving both the bookmark identifiers and the note body.

## Getting newsletters into the archive

I give each newsletter a subscription in Karakeep and a label in Gmail. n8n polls every five minutes and uses the label to choose the subscription. Publishers sometimes reuse one sender address for several newsletters. If a label matches two subscriptions, the message waits until I fix the mapping.

n8n sends the supported text and HTML parts with the original Message-ID and leaves attachments and remote resources behind. If the header is missing, Karakeep fingerprints the content. n8n adds Gmail's `Processed` label after it gets a delivery ID. If the delivery succeeds and labeling fails, resubmitting the same message returns the original ID.

![Two sample HTTP 202 replies take different n8n branches. A delivery ID selects Label Processed. A response without a delivery ID selects Label Error.]({{ '/assets/img/making-my-notes-useful-again/newsletter-receipt-branches.png' | relative_url }})

*Both fixtures return HTTP 202. Only the response with a delivery ID passes the workflow's receipt check.*

The delivery ID means Karakeep has accepted the issue durably. Its import worker can still be waiting to save a bookmark. The worker looks for a web edition of the issue, such as a “View in browser” link, and saves it as a link bookmark when it finds one. An issue without a usable web edition becomes a sanitized text bookmark. Links to stories mentioned inside the email stay part of the issue.

A different issue can point to a web edition I've already saved. In that case the worker adds the newsletter source to the existing bookmark, so I can still find it through the subscription.

If Gmail shows `Processed` and I can't find the bookmark, I check the subscription's Deliveries view for the worker result. An `Error` label sends me back to the routing or submission step. Once I've corrected the problem, I can remove the label to make the message eligible for the next poll. The workflow leaves execution payload retention off, so I look for the original email in Gmail.

An isolated September test submitted two sample issues twice each. The worker initially saved the link fixture as text because its “View in browser” URL used a reserved `.invalid` host. With a unique path on `example.com`, the worker saved a link bookmark even though the test instance couldn't crawl the page. Karakeep returned the original IDs on replay. After the worker finished, a search by newsletter source and subscription ID found two bookmarks from the four submissions, one link and one text.

## What happens when I save a video

The media pipeline tries an existing transcript or captions before asking the local transcription service for audio. A supported YouTube bookmark imported by the plugin can enter that pipeline when the capture has a bookmark ID and explicitly identifies the video URL. YouTube links in the body of a newsletter can't start video jobs.

The job records the capture path and a hash of the source. Seeing the same capture at the same revision reuses the job. Before an analysis can be saved, the review path checks that the capture still matches the revision the job used. The bookmark stays in the archive if processing stops before there's an analysis to review.

For videos without usable public captions, the host service acquires bounded audio with yt-dlp, checks the file with ffprobe, and uses ffmpeg to prepare chunks for Whisper. The resulting transcript goes through the same analysis path as captions. I can check an analysis claim against a transcript excerpt before approving a separate note in Obsidian.

## Filing and finding notes

When I have a thought worth keeping, I want to write it down before deciding where it belongs. Vault-AI can propose tags and frontmatter corrections in the unclassified inbox. It tries fixed rules first. A capture with a recognized source type can get a local proposal from its metadata alone.

When the rules can't classify a note, I can file it myself or separately approve sharing that note's title and bounded text with Jev, the hosted classifier. Vault paths and other notes stay local. Vault-AI turns the category and cited excerpt into a local proposal. I still have to approve the proposed metadata or move before anything changes in the vault.

I also use Miyo to find older notes that might belong with something I've just saved. A proposed backlink has to name a search candidate and cite text that Vault-AI can still find in that note. I see the excerpt and the exact edit when I review it. If the target's content hash changes while the proposal is waiting, I need a new review.

## Reading away from the Mac

I read from Karakeep and review note changes away from my Mac through Tailscale Serve. It proxies private HTTPS requests to selected services listening on loopback. Karakeep and the Approval Inbox still require their own sign-ins. Vault-AI, the model router, and the database stay off the Serve allowlist.

I'd still recommend Reader to someone who wants to read and highlight without maintaining an import. I wanted to keep the archive myself and be able to open the source next to my own notes. When one of those copies goes missing, I now know to check for a bookmark in Karakeep before I start looking at filenames in Obsidian.
