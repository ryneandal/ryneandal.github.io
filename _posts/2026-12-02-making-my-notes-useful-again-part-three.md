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

Sometimes I remember roughly when I worked on a note and have no idea what I called it. In October I asked GPT-OSS to list up to ten files modified after August 1. It picked the right tool, added three filters I hadn't asked for, and still returned HTTP 200.

Switchyard, the router in front of my local models, returned HTTP 200 on all 76 requests. Each of the four routes got eight strict tool fixtures twice and three requests for the protocol trial. The GPT-OSS routes, `general` and `general-reasoning`, shared a model digest, and the strict requests omitted reasoning effort. Each passed 10 of 16 strict attempts.

## The extra filters on a file search

The fixture in `evaluation/tool-reliability/experiment.yaml` asks for up to ten indexed files modified after `2026-08-01`, with no other filters. The grader compares the parsed arguments for `list_files` with this exact object.

```json
{"mtime_after": "2026-08-01", "limit": 10}
```

GPT-OSS also sent `title`, `file_path`, and `mtime_before` as empty strings. The schema accepts strings for all three optional fields, so the call passed schema validation. It failed the argument comparison because it supplied three extra keys. I stopped at the arguments and didn't run the search against my vault.

The web-search fixture asks for three results for `Ollama tool calling documentation`. GPT-OSS chose `web_search` and added an empty `time_range`, which failed schema validation because the field only accepts three specific values. The saved-chat search for `database migration` came back without a tool call.

Both GPT-OSS routes failed those three tasks on both repetitions. `general-fast` and `general-strong` each passed all 16 attempts.

All four routes passed the protocol trial. They could answer a plain chat request, choose `lookup_weather` for Madrid, and use the synthetic result I sent under the returned call ID without asking for another tool. That tool has one required argument. The trial never asked the model to leave out an optional field.

## The tool definition GPT-OSS saw

Ollama's installed GPT-OSS template rendered `time_range` as a required string. The client's schema requires only `query` and allows `time_range` to be omitted. When present it must be `day`, `month`, or `year`. Both the optional marker and the allowed values disappeared in the TypeScript-style declaration sent to GPT-OSS.

The first line is from the installed template's output. The second is the field declaration the regression test expects from the corrected template.

```typescript
time_range: string,
time_range?: "day" | "month" | "year",
```

The grader still used the client schema. To reproduce the discrepancy, I rendered the three captured requests through Ollama's template code offline and checked the tool declarations. That test runs without loading model weights.

I raised the sampling temperature from zero to one and reran the three failures. The saved-chat search produced the expected call, and the two argument failures remained. A separate run with high reasoning effort at temperature zero passed none of the three.

The patch renders top-level parameters omitted from the schema's `required` array as optional and preserves enum values. I made a control alias with the original template and a candidate alias with both changes. They ran the same captured request bodies with the same model weights and sampling settings, and both aliases went through the same creation procedure.

My first control alias used symlinks to the production weight blobs. Creating the alias changed the timestamp on one of those blobs. Its hash still matched the lock, but creating a test alias was supposed to leave production files alone. I discarded that trial and gave each side its own copy-on-write files.

The control passed 0 of 3 captured requests, and the corrected alias passed 3 of 3. With the corrected template, `general` and `general-reasoning` each passed 16 of 16 strict attempts and the separate protocol trial. The correction stayed out of production. Those scores tell me how the aliases handled the captured requests and the fixed suite. I'd use a different test to check a nested schema or a full agent session.

![With the same client tool schemas, GPT-OSS passed 0 of 3 matched attempts with the original Ollama template and 3 of 3 with the correction. Both corrected routes passed 16 of 16 in the full suites.]({{ '/assets/img/making-my-notes-useful-again/gpt-oss-tool-trials.png' | relative_url }})

*The first two rows are the matched three-request comparison. The last two are the full strict suites with the corrected template.*

## Comparing two notes

An earlier note recommending a smaller model and a later note about a failed tool call can look like a contradiction. I'd need to read both to see whether the earlier recommendation covered tool use. I give Vault-AI's `claim-review` operation the two paths and the question. Vault-AI sends the selected notes and the question to the `vault-knowledge` route. The model call has no tools.

Each proposed insight has to quote both notes. Vault-AI checks that a quote is long enough and occurs in the named source, then gives me a link and line number. I can check the paragraph around “works” to see whether the comparison holds up.

Vault-AI records the requested route in its audit log and leaves the text out. If I've remapped `vault-knowledge` since the comparison, Switchyard's routing telemetry tells me which backend actually answered.

## Changing the model behind that request

In November I moved `vault-knowledge` from Qwen 3.8 27B to Inkling 2 Mini. Vault-AI still sends the same route name. Switchyard uses it to pick the Ollama alias `local-ai-inkling2-mini`. I can change that mapping again without changing the route my coding client uses.

The route advertises 131,072 tokens and the generated Ollama Modelfile sets `num_ctx` to 131072. The rollout probes returned the expected alias and JSON that matched the supplied schema. I'd need a separate comparison to judge how well the new model handles my notes.

A route name alone tells me little about what ran in October. The route file points to an alias, the model inventory and Modelfile record its source and settings, and the lock pins both source and alias digests. Verification fails if a digest no longer matches. The October evaluation also records the Ollama version, the Switchyard image ID and the runner settings. Those records let me check which setup produced a result before comparing it with a later run.

In September I moved `general-reasoning` from GPT-OSS 120B to 20B while retaining its alias and 32K context. I kept a separate alias for 120B. To roll back, I'd also need to restore the matching inventory and lock. If the configured target is unavailable, Switchyard returns an error to the caller.

## Giving a recipe run a time limit

In a recipe-roundup test, the uncapped model calls timed out. A manual run with an output cap identified nine recipes and prepared Markdown for five. Four linked pages were unavailable to the fetcher. [Part Four]({{ site.baseurl }}{% post_url 2026-12-02-making-my-notes-useful-again-part-four %}) uses a smaller sample roundup to show what I check before saving a recipe note.

[← Previous: Part Two]({{ site.baseurl }}{% post_url 2026-12-02-making-my-notes-useful-again-part-two %}) · [Next: Part Four →]({{ site.baseurl }}{% post_url 2026-12-02-making-my-notes-useful-again-part-four %})
