---
layout: post
title: "Making My Notes Useful Again, Part Three"
subtitle: "From Saved Recipe to Approved Write"
date: 2026-12-02
author: Ryne Andal
published: true
series: "Making My Notes Useful Again"
series_part: 3
categories:
  - ai
  - automation
  - productivity
  - personal
tags:
  - obsidian
  - n8n
  - local-ai
  - recipes
excerpt: >
  I follow a lentil salad from a test roundup to the Markdown I would approve. Then I look at what the saved plan, receipt, audit log, and note can tell me if the reply goes missing.
---

I'd like to get recipes out of the articles I've saved in Obsidian that I can actually cook from. The test roundup *Two lunches* had two recipes. The workflow saved a plan for a lentil-salad note and left the flatbread unresolved because its page was unavailable. I could review the salad on its own. When I come back to the note in a few months, I want to know the extraction hasn't changed the recipe.

![The frozen lentil-salad proposal shows ingredients, steps, and a source reference. The flatbread is marked review-required because its page is unavailable.]({{ '/assets/img/making-my-notes-useful-again/recipe-note-preview.png' | relative_url }})

*The source link under the salad gives me the roundup to check before I cook.*

## Finding the recipe text

I give the n8n workflow the path to the saved article or let it take the next candidate from the queue. Vault-AI starts with the saved Markdown. It gives the model the roundup text and a map of the links it found there. The model identifies each recipe by title and supporting excerpt. If the recipe lives on another page, I'd rather have the model identify an existing link than give me a URL. It can name an observed link ID, which Vault-AI resolves from its own map. An unknown ID leaves the recipe unresolved.

The fetcher reads public recipe pages without running JavaScript or using my cookies. A page that needs a login or browser rendering can stay unresolved while the recipes with readable sources go ahead.

If the author has already provided structured recipe data, there's no sense asking the model to extract it from the prose. Vault-AI first compares the normalized title with the schema.org `Recipe` entries in the page's JSON-LD. If exactly one entry matches, Vault-AI checks it for ingredients and instructions before using its fields. A missing or ambiguous match, or a match with incomplete fields, sends the page text to the model for extraction. Time and servings can stay blank.

Either way, Vault-AI checks the title, ingredients, instructions, and any supplied times or servings against the acquired text. Changing “a handful of parsley” to “¼ cup parsley” fails unless the second phrase also appears there. The recipe needs an ingredient list and instructions before it can become a plan.

What those checks don't establish is that the note accurately reproduces the recipe. An ingredient can occur on the page under a different recipe. The checks can also pass when a dressing amount was omitted or two steps were put in the wrong order. I review the proposed note with the relevant source open.

## Saving the version I review

Having reviewed the proposed note against the article, I want to know that's what will be written. Vault-AI gives each new, complete recipe its own plan. I can reopen the exact Markdown and destination without running the model again. The plan holds the saved article's hash so Vault-AI can tell if the source changed before writing. Its fingerprint covers the planned write and the conditions it depends on, including that hash. The approval carries the plan ID, so even if a roundup produces several recipes I can tell which note I authorized.

![Approval Inbox showing a pending request to create one lentil-salad note and a separate approval requirement for Mealie]({{ '/assets/img/making-my-notes-useful-again/approval-inbox-recipe.png' | relative_url }})

*The pending approval covers one Obsidian note. Sending that recipe to Mealie requires a separate approval.*

The sample salad calls for two tablespoons of lemon juice. If that seems like a lot for a cup of lentils, I can open *Two lunches* from the bottom of the note and check the roundup before I pour it in.

When there is no matching receipt, Vault-AI checks that the saved roundup still matches the plan before creating the note. It writes the reviewed Markdown without fetching the recipe page again. Sending the resulting note to Mealie, my recipe manager, is a separate write I can preview and approve on its own.

## What I'd check after a lost reply

If n8n reports that creating the salad note failed, what I want to know is whether Vault-AI failed to create the note or n8n failed to get a response. I'd start with the plan ID on the approval. I'd use it to find the exact Markdown and destination I approved, then check whether the receipt matches the plan's fingerprint and expected operations. A matching receipt records an earlier application. I'd still open the note to see what's there now. If I've moved it, the receipt still points to the original path.

A dropped connection can produce that failure report even if Vault-AI already wrote the note. I'd search the mutation audit for the same plan ID to see who requested the write and what outcome was recorded.

What happens if I've edited the note by the time the request is replayed? In the sample vault below, a reminder to taste before adding salt is added between the initial apply and a separately authorized replay of the same plan. On replay, Vault-AI matches the receipt against the fingerprint and expected operations, records the replay and returns `already-applied`. It returns before rechecking the roundup or writing the recipe, so the edit stays in the note.

![Vault-AI returns applied on the first request and already-applied on replay. An edit made between requests is still in the note.]({{ '/assets/img/making-my-notes-useful-again/recipe-receipt-replay.png' | relative_url }})

*The salt reminder was added after the first write. Both requests refer to the same plan.*

## When there's a file and no receipt

What if I've created the note myself in the intervening time? Vault-AI writes the complete Markdown to a temporary file beside the destination, calls `fsync`, then uses `os.link` to give the file its final name. If I create the note after Vault-AI checks that the filename is free, the link fails and my file stays in place, even if it's empty.

The receipt and audit entry come after the hard link. A process that stops before saving the receipt can leave a complete file behind. If the audit append raises an exception after the receipt saves, the error handler removes the new receipt and leaves the recipe file in place. By then I may have opened and edited it.

With a file and no receipt, I'd compare the note with the exact Markdown in the plan. Even if they match, I still don't know who created the file. If they differ, I'd read the changes before deciding what to keep. I don't want a subsequent request making that decision for me, and the occupied path blocks another create either way. If the file and receipt are both missing, I'd check the roundup and arrange a new authorized write.

A worker whose lease has expired can no longer report an outcome. Another worker can claim the job if the approval is still valid, even if the earlier request to Vault-AI is in flight. If both requests try to create the same recipe path, the hard link prevents a second create. The second request can find the file before it can match a receipt, so I still have to check the plan and the current file. If the approval service accepts a failure report, it marks the approval terminal `failed` and future polls skip it.

## The same lost reply in my reading history

I have a similar problem with my reading history. My Apple Books adapter keeps a record of what it meant to write to Ryot before sending the request. In one regression test, reading progress starts at 20%. The adapter asks Ryot to set it to 40%, but the sync returns before it can confirm the write. The test lets the queued write finish, then simulates a manual edit to 50%.

The next Apple Books export says 60%. Ryot still says 50%, so the adapter can't confirm the pending 40% write. It reports the record as unresolved and leaves the 50% edit in place. The recipe write can stop at an occupied filename. Here the adapter has to compare the value it expected to write with what Ryot reports now.

If I come back a few months from now and can't remember whether the salad made it into my vault, I can open the plan I approved, check the receipt, and read the note as it stands. I may still have some detective work to do, but I no longer have to rely on my recollection of what the workflow did.
