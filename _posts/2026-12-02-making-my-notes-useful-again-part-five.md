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

Part Four used a lentil-salad note to show what a recipe plan contains. Suppose I've approved that plan and n8n asks Vault-AI to create the note in Obsidian. The connection drops before Vault-AI replies. n8n can report the attempt as failed even if Vault-AI already wrote the note. Before trying again, I'd want to know which write I authorized and what evidence it left behind.

## Which recipe did I approve?

A single roundup can produce a salad plan and a soup plan. The article path tells me where the recipes came from. Each plan ID identifies the exact Markdown and destination I reviewed for one recipe.

The approval service stores my decision in PostgreSQL under a separate approval ID. The approval request carries the plan ID alongside it. The two IDs let n8n correlate a result with both the decision and the write it covers.

![Approval Inbox showing a pending request to create one lentil-salad note and a separate approval requirement for Mealie]({{ '/assets/img/making-my-notes-useful-again/approval-inbox-recipe.png' | relative_url }})

*The pending approval covers one Obsidian note. Sending that recipe to Mealie requires a separate approval.*

## A worker picks up the approval

Recording my decision and claiming it for execution use separate transactions. When the dispatcher in n8n polls for work, the approval service selects an eligible row for the registered executor using `FOR UPDATE SKIP LOCKED`. Overlapping polls can take other work while that row is locked. The transaction marks the request `claimed` and sets a lease that can last only until the approval expires. It increments the attempt count when the worker claims the job, before the worker calls Vault-AI. PostgreSQL releases the row lock at commit.

Each claim comes with a new grant. The approval service stores its hash and checks it when the executor reports an outcome. A report with an expired lease is rejected. If the approval is still valid, another worker for the same executor can reclaim the job and gets a new grant. A request the first worker already sent to Vault-AI can still be in flight.

An accepted failure report takes the approval to the terminal `failed` state. The service stores the n8n execution reference and clears the grant. Future polls skip that approval. Since the vault write happens outside the PostgreSQL transaction, the file may already be there.

## One filename in the cooking folder

The n8n child workflow uses a separate approval credential to call Vault-AI. It sends the plan ID and repeats it in `confirm_plan_id`. Vault-AI recomputes the fingerprint of the stored plan and validates its identity. The fingerprint covers the planned contents and destination, along with the source path and hash. An edit to the stored Markdown under the same plan ID fails that check.

Without a matching receipt, Vault-AI checks the saved roundup against the source revision in the plan before creating the note. If I've edited the roundup since review, the write stops and I'd prepare a new plan against the revised source.

A destination can appear between a check that the filename is free and the actual write. Vault-AI writes the full Markdown to a temporary file next to the destination and calls `fsync` on that file. Then it uses `os.link` to publish the complete file under the final name and removes the temporary name. The link fails if another file already occupies the destination, even if it's empty.

After creating the file, Vault-AI saves a receipt with the plan fingerprint, reviewer, application time and recorded operations. It then appends the success audit entry. The child workflow requires a single successful response with both expected IDs, at least one operation, and a state of `applied` or `already-applied`.

## What I'd check after a lost reply

I'd start with the plan ID on the failed approval and look up Vault-AI's receipt. The approval names an n8n execution, but both the dispatcher and child workflow set `saveDataErrorExecution` to `none`. A receipt that matches the plan fingerprint and its expected operations records an earlier application. I'd open the note to see what's there now.

Vault-AI stores the receipt as JSON under the plan ID. I can look for that same ID in the mutation audit, which records the fingerprint, actor, and outcome alongside the operation. The audit gives me something to search when I've disabled execution payload retention in n8n. For the exact Markdown I approved, I'd open the saved plan.

In the sample vault below, the note gets a reminder to taste before adding salt between the initial apply and a separately authorized replay of the same plan. On replay, Vault-AI matches the receipt against the fingerprint and expected operations, records the replay and returns `already-applied`. It returns before rechecking the roundup or writing the recipe, so the edit stays in the note.

![Vault-AI returns applied on the first request and already-applied on replay. An edit made between requests is still in the note.]({{ '/assets/img/making-my-notes-useful-again/recipe-receipt-replay.png' | relative_url }})

*In the sample vault, the second request returned `already-applied` and the note still contained the salt reminder.*

For a recipe create, Vault-AI returns from the receipt without checking the destination. Moving the note after the first apply would leave the receipt pointing to the original location, and replaying the plan would leave that path empty. I'd search the vault for the moved note.

Publishing the file, writing the receipt and appending the audit entry are separate operations. A process that stops after the hard link and before saving the receipt can leave a complete file with no receipt. If saving the receipt succeeds and the audit append then raises an exception, the error handler removes the new receipt and leaves the recipe file in place. By then I may have opened and edited it.

With a file and no receipt, I'd compare the existing note with the exact Markdown saved in the plan. A match tells me I have the intended contents. A difference, such as the salt reminder, is something I'd review and might want to keep. Neither comparison establishes who created the file. The occupied destination blocks another create. If the receipt and the file are both absent, I'd check the roundup and arrange a new authorized write.

## The same lost reply in my reading history

Ryot stores mutable reading progress. An Apple Books export can bring a newer value while the adapter still needs to account for a pending write to Ryot. The adapter commits its intended operation to a local SQLite journal before sending the request. On the next run it can look for the marker attached to a new reading or read back a tracked reading's ID and progress after an update.

The sync endpoint takes an empty JSON object. The caller can start a sync, and the adapter owns the database queries and the writes. It checks Ryot through a read-only PostgreSQL connection and uses fixed GraphQL mutations without automatic transport retries. If the reply goes missing, the pending operation and the next read-back determine what the adapter can confirm.

One regression test starts at 20%. The attempted update to 40% is still unresolved when the sync returns. The test completes the queued update, simulates a manual edit to 50% in Ryot and then passes a new Apple Books export at 60%. The adapter reads back 50%, which fails to confirm the pending 40% write. The test checks that the next sync reports the source record as unresolved and leaves Ryot at 50%.

The daily-note job from [the first post](https://ryneandal.github.io/2026/10/24/making-my-notes-useful-again) has a narrower policy. It has standing permission to create today's missing note from a fixed template. A file already at that path is enough for the job to stop, even if I just created an empty note. I can open today's note and keep working in it while my dictated answers wait for their own review.
