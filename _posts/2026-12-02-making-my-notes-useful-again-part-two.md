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

In [the first post](https://ryneandal.github.io/2026/10/24/making-my-notes-useful-again), I wrote about bringing follow-ups and draft reminders from my vault into the daily note I already open. I wanted new sources to reach the same vault with their references intact and somewhere to write down why I'd kept them.

## Getting newsletters into the archive

I give each newsletter a subscription in Karakeep and a label in Gmail. A Gmail filter applies the label to incoming issues. n8n polls every five minutes and takes up to twenty pending messages per run. It fetches the subscription list each time, so adding a newsletter doesn't require a workflow edit.

A publisher can use the same sender address for several newsletters, so the import uses the Gmail label to identify the subscription. For example, `localAI/field-notes` can match a subscription named Field Notes. The matcher normalizes case, spaces, hyphens, and underscores. If two subscriptions match, n8n stops processing that message until I correct the mapping.

n8n submits the supported text and HTML parts with the original Message-ID. Attachments and remote body parts stay out of the request. When the header is missing, Karakeep uses a fingerprint of the content. Karakeep can accept a delivery before n8n finishes adding the `Processed` label. The next poll can submit the same message again, and Karakeep returns the original delivery ID for the same Message-ID and body.

![Two sample HTTP 202 replies take different n8n branches. A delivery ID selects Label Processed. A response without a delivery ID selects Label Error.]({{ '/assets/img/making-my-notes-useful-again/newsletter-receipt-branches.png' | relative_url }})

*Both fixtures return HTTP 202. Only the response with a delivery ID passes the workflow's receipt check.*

The delivery ID means Karakeep has accepted the issue durably. Its import worker can still be waiting to save a bookmark. The worker looks for a web edition of the issue, such as a “View in browser” link, and saves it as a link bookmark when it finds one. An issue without a usable web edition becomes a sanitized text bookmark. Links to stories mentioned inside the email stay part of the issue.

A delivery and a bookmark have different identities. A retry of the same message reuses the delivery receipt. A new delivery can point to a web edition already in Karakeep. In that case the importer attaches the newsletter source to the existing bookmark, which keeps the issue findable through the subscription without adding another copy of the page.

n8n puts limits on the depth, number of parts, and size of the MIME messages it parses. It forwards a small set of allowed headers and leaves embedded resources unfetched. Karakeep sanitizes the HTML it receives. The workflow also turns off execution payload retention, so a failed run doesn't leave a second copy of the email in n8n. The Gmail message and Karakeep's delivery record are where I'd look for the input and the import result.

When Gmail shows `Processed` and the bookmark is missing, I check the subscription's Deliveries view for the worker result. When Gmail shows `Error`, I check where the workflow failed to route or submit the message. Once I've corrected the problem, removing the label makes it eligible for the next poll.

An isolated September test submitted two sample issues twice each. The worker initially saved the link fixture as text because its “View in browser” URL used a reserved `.invalid` host. With a unique path on `example.com`, the worker saved a link bookmark even though the test instance couldn't crawl the page. Karakeep returned the original IDs on replay. After the worker finished, a search by newsletter source and subscription ID found two bookmarks from the four submissions, one link and one text.

## Copying a source into Obsidian

I read in Karakeep. The Markdown copy gives me somewhere to cite a passage and explain what I took from it, with the surrounding article available when I return to it.

Karakeep Sync checks for bookmarks once an hour while Obsidian is running. It imports into a dedicated folder and includes archived bookmarks, so I can finish an issue and archive it before opening the vault. When a bookmark exists in Karakeep and its Markdown copy is missing, I can run the plugin's **Sync Now** action.

The plugin imports my highlights when it creates a file. I turned off updates to existing files so the sync preserves my annotations. That means a highlight I add in Karakeep after the initial import stays there until I copy it over from the source.

![Karakeep Sync configuration with highlights enabled, archived bookmarks included, and existing-file updates disabled]({{ '/assets/img/making-my-notes-useful-again/karakeep-sync-settings.png' | relative_url }})

*The plugin checks for new bookmarks every 60 minutes while Obsidian is running.*

The first comparison during the plugin cutover found seven bookmarks without notes. Each had the same date and truncated title as an existing filename. I patched the plugin to inspect `bookmark_id` in the existing note's frontmatter. If the ID belongs to another bookmark, the plugin tries a filename with the incoming ID appended. It refuses to overwrite an occupied fallback path when its identity differs. The publisher's title can stay the same even when the filenames need to differ.

There was a separate bug in title serialization. The plugin wrapped titles containing double quotes in single quotes. An apostrophe inside that scalar needed to be doubled. Leaving it unescaped produced invalid YAML, so Vault-AI couldn't prepare metadata changes for the note.

On November 11, an inventory of 6,829 files found twelve malformed title lines. The repair added sixteen apostrophes across those lines. The bookmark IDs, URLs, and everything below the frontmatter stayed byte-for-byte identical. The plugin fix was installed that day for the next normal Obsidian restart. With existing-file updates disabled, the twelve copies in the vault needed a separate repair.

Karakeep is the source of truth for the bookmark, highlights, and reading state. The Obsidian copy holds my annotations. A reviewed classification can change its frontmatter while preserving both the bookmark identifiers and the note body.

## What happens when I save a video

The media pipeline tries an existing transcript or captions before asking the local transcription service for audio. A supported YouTube bookmark imported by the plugin can enter that pipeline when the capture has a bookmark ID and explicitly identifies the video URL. YouTube links in the body of a newsletter can't start video jobs.

The job records the capture path and a hash of the source. Seeing the same capture at the same revision reuses the job. Before an analysis can be saved, the review path checks that the capture still matches the revision the job used. The bookmark stays in the archive if processing stops before there's an analysis to review.

For videos without usable public captions, the host service acquires bounded audio with yt-dlp, checks the file with ffprobe, and uses ffmpeg to prepare chunks for Whisper. The resulting transcript goes through the same analysis path as captions. I can check an analysis claim against a transcript excerpt before approving a separate note in Obsidian.

## Filing and finding notes

When I have a thought worth keeping, I want to write it down before deciding where it belongs. I use n8n to prepare tags, classification, and frontmatter corrections in the unclassified inbox. A frontmatter rule can fill in `type: inbox` from the folder. The classifier checks fixed rules first, so an imported capture with a recognized source type can get a local proposal from its metadata.

If those rules can't classify a note, it waits for manual classification unless I approve sending text to the hosted Jev service. Vault-AI checks the scope of that approval before sending the title, bounded body text, and excerpts from that note. Vault paths and other notes stay local.

Jev can choose from the supplied categories and cite an excerpt. Vault-AI uses its local taxonomy to turn that decision into proposed metadata and, for notes eligible to move, a destination. I review that change separately from the approval to send text.

I also use Miyo to find older notes that might belong with something I've just saved. Vault-AI turns the search results into a bounded list of candidates with paths and excerpts, each tied to an evidence ID. A proposed backlink has to refer to one of those candidates and cite evidence from the target note. When the evidence is thin, the workflow can return without proposing a link.

Vault-AI checks that the quote still occurs in the target before preparing the review. The proposal shows the exact changes to the backlinks block and retains the reason and citation. The plan records the target note's content hash. If I edit that note while the proposal is waiting, apply rejects the stale plan and I need a new review.

## Reading away from the Mac

I use Tailscale to read from Karakeep and review note changes when I'm away from the Mac. The Docker ports published on the host bind to loopback. Tailscale Serve proxies private HTTPS requests to selected loopback addresses, including Karakeep and the Approval Inbox. Each application still requires its own authentication. The database, Vault-AI, and the model router stay off the Serve allowlist.

The private HTTPS route can remain reachable when an application behind it has stopped. A request can reach the proxy while Karakeep is down, and the upstream error gives me somewhere to start checking.

I still recommend Reader to someone who wants a reading app with less to maintain. Running the archive myself means I have to deal with things like seven missing bookmarks and a title serializer that trips over an apostrophe. I took that on so I can control how sources reach Obsidian and keep my notes beside the passages I saved.
