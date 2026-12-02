---
layout: post
title: "Making My Notes Useful Again, Part Three"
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
  - local-ai
  - switchyard
  - model-evaluation
excerpt: >
  Keeping model names out of my workflows makes them easier to change. Deciding
  whether a replacement helps takes more than getting a successful response.
---

Sometimes I remember roughly when I worked on a note and have no idea what I called it. In October I asked GPT-OSS to list up to ten files modified after August 1. It picked the right tool and added three filters I hadn't asked for.

In Part Two I wrote about getting reading material into Obsidian. This fixture let me check what an assistant would send to the search tool when I wanted to find something there, without running a search against my vault.

I sent 76 requests through Switchyard, the router in front of my local models, and all 76 came back HTTP 200. Each of the four routes got the same eight strict tool fixtures twice, plus three requests for a protocol trial. The two GPT-OSS routes, `general` and `general-reasoning`, shared a model digest, and the strict requests omitted reasoning effort. Each passed 10 of 16 strict attempts.

## The extra filters on a file search

The fixture in `evaluation/tool-reliability/experiment.yaml` asks for up to ten indexed files modified after `2026-08-01`, with no other filters. The grader compares the parsed arguments for `list_files` with this exact object.

```json
{"mtime_after": "2026-08-01", "limit": 10}
```

GPT-OSS also sent `title`, `file_path`, and `mtime_before` as empty strings. The schema accepts strings for all three optional fields, so the call passed schema validation. It failed the argument comparison because it supplied three extra keys. The fixture stops there. How the index would handle those empty filters is a separate question.

The web-search fixture asks for three results for `Ollama tool calling documentation`. GPT-OSS chose `web_search` and added an empty `time_range`, which failed schema validation because the field only accepts three specific values. The saved-chat search for `database migration` came back without a tool call.

Both GPT-OSS routes failed those three tasks on both repetitions. `general-fast` and `general-strong` each passed all 16 attempts.

The three protocol requests tested plain chat, selection of `lookup_weather` for Madrid, and continuation after the tool call. For the continuation I sent a synthetic result under the returned call ID. The final reply had to mention 23 and sunny without requesting another tool. All four routes handled that sequence. The weather tool takes one required argument, so the trial never exercised a model's choice to omit an optional field.

## The tool definition GPT-OSS saw

Ollama's installed GPT-OSS template rendered `time_range` as a required string. The client's schema requires only `query` and allows `time_range` to be omitted. When present it must be `day`, `month`, or `year`. Both the optional marker and the allowed values disappeared in the TypeScript-style declaration sent to GPT-OSS.

The first line is from the installed template's output. The second is the field declaration the regression test expects from the corrected template.

```typescript
time_range: string,
time_range?: "day" | "month" | "year",
```

The grader still used the client schema. To reproduce the discrepancy, I rendered the three captured requests through Ollama's template code offline and checked the tool declarations. That test runs without loading model weights.

I raised the sampling temperature from zero to one and reran the three failures. The saved-chat search produced the expected call, and the two argument failures remained. A separate run with high reasoning effort at temperature zero passed none of the three.

The patch uses `required` to mark optional top-level parameters and includes the literal values for enums. I made a control alias with the original template and a candidate alias with the correction. They ran the same captured request bodies with the same model weights and sampling settings, and both aliases went through the same creation procedure.

An earlier setup used symlinks to the original weight blobs. Ollama changed a shared file's timestamp when it created the alias. The file still matched the locked hash. I excluded that trial and gave each side its own copy-on-write files.

The control passed 0 of 3 captured requests, and the corrected alias passed 3 of 3. With the corrected template, `general` and `general-reasoning` each passed 16 of 16 strict attempts and the separate protocol trial. The correction stayed out of production. These runs cover the captured requests and the fixed suite. Arbitrary nested tool schemas and real agent clients still need their own tests.

![With the same client tool schemas, GPT-OSS passed 0 of 3 matched attempts with the original Ollama template and 3 of 3 with the correction. Both corrected routes passed 16 of 16 in the full suites.]({{ '/assets/img/making-my-notes-useful-again/gpt-oss-tool-trials.png' | relative_url }})

*The first two rows are the matched three-request comparison. The last two are the full strict suites with the corrected template.*

## Comparing two notes

I use a separate Vault-AI workflow when I want to compare what two notes say. For example, an earlier recommendation for a smaller model and a later note about a failed tool call can look like a contradiction. I'd need to read both to see whether the earlier recommendation covered tool use.

I give `claim-review` the paths and describe what I want to compare. Vault-AI assigns `s0` to the first note and `s1` to the second. It sends their text and the requested sections to Switchyard's OpenAI-compatible chat endpoint in JSON mode, with `vault-knowledge` in the `model` field. The model receives no tools.

The draft keeps observations, interpretations and questions separate. Each insight has to cite both notes. Vault-AI checks that every quote contains at least four words and 24 characters and occurs in the source it names. The rendered Markdown gives me the source link, the line number where the quote starts and the preceding heading when there is one.

The lookup verifies that the quotation comes from the named note. Whether it supports the interpretation depends on the surrounding text. I still need to read the paragraph that says the smaller model “works.” The workflow allows empty sections and requires an uncertainty entry with some text in it. Judging whether the draft missed evidence is part of reading it.

The per-note limit in Vault-AI is 12,000 bytes. The reader calls `handle.read(MAX_SOURCE_BYTES + 1)`. If that extra byte is there, Vault-AI rejects the whole note before it calls the model. Across the selected sources, the limit is 24,000 bytes. A separate existing target counts toward that total when the workflow includes it as context. Changing the model's context window in Ollama doesn't change how much of my writing Vault-AI accepts.

For a comparison, Vault-AI's audit records show the source and state accesses and the route it requested. Switchyard's routing telemetry tells me which backend handled the request. That's where I'd look if a result changed after I remapped `vault-knowledge`. The vault audit omits the note text, prompts, and quotations. If I ask the workflow to save a plan, the private review state keeps the full content I need to inspect before approving it.

## Changing the model behind that request

In November I moved `vault-knowledge` from Qwen 3.8 27B to Inkling 2 Mini. Vault-AI still sends the same route name. Switchyard runs in Docker and forwards the request to native Ollama on the Mac using the configured alias, `local-ai-inkling2-mini`. The route file also points `agent-strong`, `general-strong` and `odysseus-synthesis` at that alias. If I need a different model for note comparison later, I can change where `vault-knowledge` points while the coding client keeps sending `agent-strong`.

Switchyard advertises 131,072 tokens for those routes, and the generated Ollama Modelfile sets `num_ctx` to 131072. The rollout probes on each route returned the Inkling alias and a response matching the supplied JSON schema. That checked the route mapping and structured output for the probe. The configured window describes the setup. Knowing how well the model uses that window or compares a pair of notes would take other tests.

A route name alone tells me little about what ran in October. The route file points to an alias, the model inventory and Modelfile record its source and settings, and the lock pins both source and alias digests. Verification fails if a digest no longer matches. The October evaluation also records the Ollama version, the Switchyard image ID and the runner settings. Those records let me check which setup produced a result before comparing it with a later run.

Back in September I used the same arrangement to change `general-reasoning` from GPT-OSS 120B to 20B. Its alias and 32K context stayed put, so my research workspace, which shared the alias, picked up the change. I kept a separate alias for the 120B model in case I wanted to roll back. I'd have to restore its matching inventory and lock as well. If the configured target is unavailable, the caller gets an error. Switchyard has no fallback route for it.

Switchyard gives Ollama one attempt with a 600-second timeout. Vault-AI can set a shorter deadline on its own requests.

## Giving a recipe run a time limit

In a recipe-roundup test, the uncapped model calls timed out. A manual run with an output cap identified nine recipes and prepared Markdown for five. Four linked pages were unavailable to the fetcher.

Vault-AI identifies recipes in the roundup, then handles each separately. For any step that needs inference it uses the recipe workflow's configured route and limits. The default route is `general-fast`.

Vault-AI allows 2,048 output tokens and 120 seconds per model call by default. A page fetch has a separate 20-second allowance. Before starting each recipe, Vault-AI checks the elapsed time against a 900-second run budget. A recipe that has already started can finish past that budget.

Failure to identify the recipes leaves the queue item pending with `compilation_inference_unavailable`. Once Vault-AI has the list, an extraction timeout can leave one recipe unresolved while the others still return proposed Markdown. The audit records the source and requested route, plus elapsed time and result counts for completed batches. The four unresolved recipes from the manual run still needed readable source pages. For the five that made it through, approval depended on being able to check the ingredients and steps against those sources. That's where Part Four picks up.
