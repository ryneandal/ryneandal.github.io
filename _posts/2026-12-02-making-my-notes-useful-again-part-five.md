---
layout: post
title: "Making My Notes Useful Again, Part Five"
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
  - n8n
  - automation
excerpt: >
  Approving a recipe note still leaves the system with a write to complete.
  Keeping the plan and its result gives me somewhere to start when a response
  goes missing, though recovery depends on the workflow involved.
---

Suppose I've approved the lentil-salad plan from Part Four. n8n asks Vault-AI to create the note in Obsidian, and the connection drops before Vault-AI replies. n8n can report the attempt as failed even if Vault-AI already wrote the note. Before trying again, I'd want to know which write I authorized and what evidence it left behind.

## The plan ID on the approval

One roundup can produce several recipe plans. The plan ID tells me exactly which Markdown and destination I approved. The approval service records my decision under its own ID and carries the plan ID with it, so I can look up the write from the decision.

![Approval Inbox showing a pending request to create one lentil-salad note and a separate approval requirement for Mealie]({{ '/assets/img/making-my-notes-useful-again/approval-inbox-recipe.png' | relative_url }})

*The pending approval covers one Obsidian note. Sending that recipe to Mealie requires a separate approval.*

## What I'd check after a lost reply

I'd take the plan ID from the approval and look for the receipt JSON in Vault-AI. A receipt that matches the saved plan's fingerprint and expected operations records an earlier application. I'd still open the note to see what's there now.

I can also search the mutation audit for the plan ID and see who asked for the write and how it ended. The approval records an n8n execution reference, but the dispatcher and child workflow both set `saveDataErrorExecution` to `none`. For the exact Markdown I approved, I'd open the saved plan.

In the sample vault below, the note gets a reminder to taste before adding salt between the initial apply and a separately authorized replay of the same plan. On replay, Vault-AI matches the receipt against the fingerprint and expected operations, records the replay and returns `already-applied`. It returns before rechecking the roundup or writing the recipe, so the edit stays in the note.

![Vault-AI returns applied on the first request and already-applied on replay. An edit made between requests is still in the note.]({{ '/assets/img/making-my-notes-useful-again/recipe-receipt-replay.png' | relative_url }})

*In the sample vault, the second request returned `already-applied` and the note still contained the salt reminder.*

A recipe-create replay returns from the receipt without checking the destination. If I'd moved the note since the original write, the receipt would still point to the old path. I'd search the vault for the note.

## When there's a file and no receipt

To apply the plan, n8n uses a separate credential and sends the plan ID again in `confirm_plan_id`. Vault-AI checks the plan fingerprint. If there's no matching receipt, it checks the saved roundup's revision before it tries to write.

Vault-AI writes the complete Markdown to a temporary file beside the destination, calls `fsync`, then uses `os.link` to give the file its final name. If I create the note after Vault-AI checks that the filename is free, the link fails and my file stays in place, even if it's empty.

The receipt and audit entry come after the hard link. A process that stops before saving the receipt can leave a complete file behind. If the receipt saves and the audit append then raises an exception, the error handler removes the new receipt and leaves the recipe file in place. By then I may have opened and edited it.

With a file and no receipt, I'd compare the note with the exact Markdown in the plan. A match tells me I have the intended contents. A difference, such as the salt reminder, is something I might want to keep. Neither comparison establishes who created the file, and the occupied path blocks another create. If I find neither a receipt nor a file, I'd check the roundup and arrange a new authorized write.

## When another worker can try

The approval service claims work in PostgreSQL with `FOR UPDATE SKIP LOCKED` and issues a grant for the lease. Once the lease expires, the old grant can't report an outcome. Another worker can claim the job if the approval is still valid, even if the earlier request to Vault-AI is in flight. If the service accepts a failure report, it marks the approval terminal `failed` and future polls skip it. The vault write happens outside that transaction, so I still need to check the file and receipt.

## The same lost reply in my reading history

The Apple Books adapter has a similar problem with reading progress in Ryot. It commits the intended operation to a local SQLite journal before sending the write. On the next run it can look for a marker on a new reading or read back the ID and progress of an existing one.

The adapter reads Ryot through a read-only PostgreSQL connection and uses fixed GraphQL mutations without automatic transport retries. If the reply goes missing, I have the pending operation and what Ryot reports now.

One regression test starts at 20%. The attempted update to 40% is still unresolved when the sync returns. The test completes the queued update, simulates a manual edit to 50% in Ryot and then passes a new Apple Books export at 60%. The adapter reads back 50%, which fails to confirm the pending 40% write. The test checks that the next sync reports the source record as unresolved and leaves Ryot at 50%.

The daily-note job from [the first post](https://ryneandal.github.io/2026/10/24/making-my-notes-useful-again) can stop as soon as it finds today's file, even if I just created an empty note. For reading progress, seeing 50% is enough reason to leave it alone. Applying 60% would replace an intervening edit while the 40% write was still unresolved.

If I come back later and can't remember whether the salad made it into my vault, I can open the plan I approved, check the receipt, and read the note as it stands. Then I can pick up where I stopped.
