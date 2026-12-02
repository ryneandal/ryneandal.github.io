---
layout: post
title: "Making My Notes Useful Again, Part Four"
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
  - miyo
  - local-ai
  - recipes
  - knowledge-management
excerpt: >
  Turning a saved recipe into a cooking note means keeping enough evidence to
  check it. I've separated finding the material from preparing the exact note
  I review, with missing details left visible.
---

When I'm cooking from a saved article, I want the ingredients and steps in a note I can keep open. I mentioned [the workflow in Part One](https://ryneandal.github.io/2026/10/24/making-my-notes-useful-again), and the roundup run in Part Three showed what happens when some pages are unavailable. For each recipe the workflow can read, I want to be able to check the proposed note against its source before I take it into the kitchen.

## Picking up a saved article

Suppose a roundup has a lentil salad in the body, tomato soup on a linked page and a flatbread recipe behind a login. The saved article might be enough for the salad. The soup needs another source, and the flatbread may stay unresolved.

I can pass a saved note's path to the n8n workflow or let it take the next candidate from the queue. Miyo helps me find the note when I don't remember where I filed it. Vault-AI starts extraction from the Markdown at the selected path.

For the queue, Vault-AI looks for `recipe_compilation: true` in the note's frontmatter or in a pending classification plan for that path and file hash. The second path lets extraction start before I've approved filing the roundup. A numbered recipe title can qualify as a discovery hint in supported folders such as the unclassified inbox. Karakeep captures require an explicit compilation signal.

Vault-AI hashes the saved Markdown before reading recipes from its body. With link fetching enabled it can fetch the original article if the note is little more than a URL. Vault-AI uses the fetched text for extraction and keeps the saved Markdown hash as the write precondition.

## Finding the recipe text

The model gets the roundup text and a map of links parsed from it. Its response identifies each recipe by title and supporting excerpt. For a linked recipe it can also name an observed link ID. Vault-AI checks the title and excerpt against the roundup and resolves the ID from its own map. An unknown ID leaves the recipe unresolved.

The fetcher accepts public HTTP and HTTPS pages and checks each redirect. It follows at most four redirects and downloads at most 2 MB per page. It reads the response without running JavaScript or using my cookies. A recipe that needs a login or browser rendering can remain unresolved while the others go ahead. The fetch ends at the recipe page.

Vault-AI first compares the normalized title with the schema.org `Recipe` entries in the page's JSON-LD. If exactly one entry matches, Vault-AI checks it for ingredients and instructions before using its fields. A missing or ambiguous match, or a match with incomplete fields, sends the page text to the model for extraction. Time and servings can stay blank.

Both paths go through the same checks. Vault-AI decodes HTML entities and collapses whitespace before testing whether the title, ingredients, instructions and any supplied times or serving values occur in the acquired text. Changing “a handful of parsley” to “¼ cup parsley” fails unless the second phrase also appears in that text. Vault-AI rejects an extraction marked incomplete, one with an empty ingredient or instruction list, or one whose title fails the normalized comparison.

An ingredient can occur on the page under a different recipe. The checks can also pass when a dressing amount was omitted or two steps were put in the wrong order. I review the proposed note with the relevant source open.

## Saving the version I review

Vault-AI derives a linked recipe's source ID from the final URL. It drops known tracking parameters, keeps the remaining query values and carries over the fragment from the original link in the roundup. For an inline recipe it uses the compilation URL or local path and the normalized recipe title. Two recipes can share the title “Tomato Soup” without sharing an ID. Vault-AI uses the source ID to choose a destination and look up an existing note or pending plan.

Vault-AI's preview returns the proposed Markdown and each recipe's outcome without saving a plan. The n8n webhook returns a summary. In planning mode, Vault-AI saves a separate create plan for each new, complete recipe. The plan holds the exact Markdown, destination and hash of the saved article, so I can reopen the version I'm approving without running the model again.

A repeat run against the same saved revision can reuse its recorded result. Once a missing source is available, I can ask Vault-AI to retry unresolved recipes. It may fetch linked pages again while finding the recipes, and it reuses successful notes and valid pending plans.

Vault-AI takes an exclusive file lock before recipe extraction makes any model calls. The same lock covers all extraction runs. An overlapping request gets `409 recipe_compilation_already_running`. The process releases the lock on exit, so an interrupted run doesn't leave a reservation that I have to clear. The audit entry for a completed batch records the saved source path, requested route, elapsed time, and counts by outcome. The proposed recipe text stays in the review artifacts.

![The frozen lentil-salad proposal shows ingredients, steps, and a source reference. The flatbread is marked review-required because its page is unavailable.]({{ '/assets/img/making-my-notes-useful-again/recipe-note-preview.png' | relative_url }})

*The sample run saved a plan for the salad and marked the flatbread as needing review. It exercised two recipes from the example.*

Before creating a note, Vault-AI checks the saved roundup against the plan. Editing or moving the source calls for a new proposal. The recipe note records `compilation_source` for the roundup and `extraction_sha256` for the hash of the text Vault-AI used. For a linked recipe, that hash comes from the recipe page's extracted text. Apply checks the local roundup and writes the frozen Markdown without checking for a later correction to the linked page.

After I approve the plan, Vault-AI creates the note in my cooking folder and leaves the roundup in place. The new note starts in `automation_state: sync-pending`. Sending it to Mealie, my recipe manager, is a separate write that I can preview and approve on its own.

The sync adapter looks up the Mealie recipe by source ID even if I've renamed the Markdown file. It compares a hash of the proposed payload with the one recorded for the managed recipe. For notes from a roundup, a different payload produces a conflict for review. If the publisher changes a recipe later, I still have to open the source and decide which version I want to cook from.
