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

In the sample run below, the workflow saved a plan for a lentil-salad note and left the flatbread unresolved because its page was unavailable. I could review the salad on its own.

When I'm cooking from a saved article, I want the ingredients and steps in a note I can keep open. I mentioned [the workflow in Part One](https://ryneandal.github.io/2026/10/24/making-my-notes-useful-again). Before I cook from a note like this one, I want to be able to check it against the article.

![The frozen lentil-salad proposal shows ingredients, steps, and a source reference. The flatbread is marked review-required because its page is unavailable.]({{ '/assets/img/making-my-notes-useful-again/recipe-note-preview.png' | relative_url }})

*The salad plan contains the Markdown I'd approve. The flatbread still needs a readable source.*

## Picking up a saved article

For the walkthrough, suppose a roundup has a lentil salad in the body, tomato soup on a linked page and a flatbread recipe behind a login. The saved article might be enough for the salad. The soup needs another source, and the flatbread may stay unresolved.

I can pass a saved note's path to the n8n workflow or let it take the next candidate from the queue. Miyo helps me find the note when I don't remember where I filed it. Vault-AI starts extraction from the Markdown at the selected path.

For the queue, Vault-AI looks for `recipe_compilation: true` in the note's frontmatter or in a pending classification plan for that path and file hash. The second path lets extraction start before I've approved filing the roundup. A numbered recipe title can qualify as a discovery hint in supported folders such as the unclassified inbox. Karakeep captures require an explicit compilation signal.

If a saved note is little more than a URL, Vault-AI can fetch the original article when link fetching is enabled. It keeps a hash of the saved Markdown either way, so it can check that file before writing a recipe note.

## Finding the recipe text

The model gets the roundup text and a map of links parsed from it. Its response identifies each recipe by title and supporting excerpt. For a linked recipe it can also name an observed link ID. Vault-AI checks the title and excerpt against the roundup and resolves the ID from its own map. An unknown ID leaves the recipe unresolved.

The fetcher accepts public HTTP and HTTPS pages and checks each redirect. It follows at most four redirects and downloads at most 2 MB per page. It reads the response without running JavaScript or using my cookies. A recipe that needs a login or browser rendering can remain unresolved while the others go ahead. The fetch ends at the recipe page.

Vault-AI first compares the normalized title with the schema.org `Recipe` entries in the page's JSON-LD. If exactly one entry matches, Vault-AI checks it for ingredients and instructions before using its fields. A missing or ambiguous match, or a match with incomplete fields, sends the page text to the model for extraction. Time and servings can stay blank.

Either way, Vault-AI checks the title, ingredients, instructions, and any supplied times or servings against the acquired text. Changing “a handful of parsley” to “¼ cup parsley” fails unless the second phrase also appears there. The recipe needs an ingredient list and instructions before it can become a plan.

An ingredient can occur on the page under a different recipe. The checks can also pass when a dressing amount was omitted or two steps were put in the wrong order. I review the proposed note with the relevant source open.

## Saving the version I review

A linked recipe gets its source ID from the resolved URL, with known tracking parameters removed and the original section fragment preserved. An inline recipe uses the roundup's URL or path and the normalized recipe title. Two recipes called “Tomato Soup” can belong to different sources. The ID lets Vault-AI find an existing note or plan for the right one.

Preview shows what happened to each recipe without saving a plan. In planning mode Vault-AI saves the exact Markdown, destination, and saved article hash for each new, complete recipe. I can reopen the version I'm approving without running the model again.

When a missing page becomes available, I can retry unresolved recipes against the same saved roundup. Vault-AI may fetch pages again while finding the recipes, and it reuses successful notes and valid pending plans.

Vault-AI takes one file lock for extraction. If a batch is already running, a second request gets `409 recipe_compilation_already_running`. For a completed batch, I can check the audit for the source path, route, elapsed time, and counts. I open the review artifact to see the proposed recipe.

Before creating the note, Vault-AI checks whether the saved roundup still matches the plan. The new note records the roundup under `compilation_source` and the hash of the text used for extraction under `extraction_sha256`. For a linked recipe, that's the text from the recipe page. Apply writes the reviewed Markdown without fetching that page again.

After I approve the plan, Vault-AI creates the note in my cooking folder and leaves the roundup in place. The new note starts in `automation_state: sync-pending`. Sending it to Mealie, my recipe manager, is a separate write that I can preview and approve on its own.

If I rename the Markdown file, the sync adapter can still find the Mealie recipe by source ID. If the payload for a roundup recipe has changed, the adapter flags a conflict for me to review.

The sample salad calls for two tablespoons of lemon juice. If that seems like a lot for a cup of lentils, I can open *Two lunches* from the bottom of the note and check the roundup before I pour it in.
