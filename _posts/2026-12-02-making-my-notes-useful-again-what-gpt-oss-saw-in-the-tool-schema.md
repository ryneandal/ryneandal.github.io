---
layout: post
title: "Making My Notes Useful Again, Part Two"
subtitle: "What GPT-OSS Saw in the Tool Schema"
date: 2026-12-02
author: Ryne Andal
published: true
series: "Making My Notes Useful Again"
series_part: 2
categories:
  - ai
  - automation
  - productivity
  - personal
tags:
  - local-ai
  - switchyard
  - model-evaluation
  - ollama
excerpt: >
  GPT-OSS picked the right tool and sent three filters I hadn't asked for. Switchyard returned HTTP 200. Two fixtures failed on their arguments, so I checked what Ollama's template actually told the model about optional fields.
---

Sometimes I remember roughly when I worked on a note and have no idea what I called it. Being able to search based on what I remember is part of the appeal of this setup. In an October test fixture, I asked GPT-OSS to list up to ten files modified after August 1. It picked the right tool and added three filters I hadn't asked for. The request still came back HTTP 200. Had I been looking at the response code alone, I'd have had little reason to investigate.

## The extra filters on a file search

For the fixture in `evaluation/tool-reliability/experiment.yaml`, the grader compares the parsed arguments for `list_files` with this exact object.

```json
{"mtime_after": "2026-08-01", "limit": 10}
```

GPT-OSS also sent `title`, `file_path`, and `mtime_before` as empty strings. The schema accepts strings for all three optional fields, so the call passed schema validation. It failed the argument comparison because it supplied three extra keys. I stopped at the arguments and didn't run the search against my vault.

Switchyard, the router in front of my local models, returned HTTP 200 on all 76 requests. Each of the four routes got eight strict tool fixtures twice and three requests for the protocol trial. The GPT-OSS routes, `general` and `general-reasoning`, shared a model digest, and the strict requests omitted reasoning effort. Each passed 10 of 16 strict attempts.

The web-search fixture asks for three results for `Ollama tool calling documentation`. GPT-OSS chose `web_search` and added an empty `time_range`, which failed schema validation because the field only accepts three specific values. The saved-chat search for `database migration` came back without a tool call.

Both GPT-OSS routes failed those three tasks on both repetitions. `general-fast` and `general-strong` each passed all 16 attempts.

All four routes passed the protocol trial. They could answer a plain chat request, choose the weather tool for Madrid, and use the synthetic result without asking for another tool. That established that the basic mechanics worked, but the weather tool has one required argument. I wasn't testing whether the model could leave out an optional field.

## The tool definition GPT-OSS saw

I wanted to see what the model had actually been told about those arguments. Ollama's installed GPT-OSS template rendered `time_range` as a required string. The client's schema requires only `query` and allows `time_range` to be omitted. When present it must be `day`, `month`, or `year`. Both the optional marker and the allowed values disappeared in the TypeScript-style declaration sent to GPT-OSS.

The first line is from the installed template's output. The second is the field declaration the regression test expects from the corrected template.

```typescript
time_range: string,
time_range?: "day" | "month" | "year",
```

I was grading the model against a schema containing information it hadn't been given. To reproduce the discrepancy, I rendered the three captured requests through Ollama's template code offline and checked the tool declarations. There's no need to load the model weights to run that particular test.

I raised the sampling temperature from zero to one and reran the three failures. The saved-chat search produced the expected call, and the two argument failures remained. A separate run with high reasoning effort at temperature zero passed none of the three.

I wanted to isolate the effect of correcting the tool declaration. The patch renders top-level parameters omitted from the schema's `required` array as optional and preserves enum values. I made a control alias with the original template and a candidate alias with both changes. They ran the same captured request bodies with the same model weights and sampling settings, and both aliases went through the same creation procedure.

My first control alias used symlinks to the production weight blobs. Creating the alias changed the timestamp on one of those blobs. Its hash still matched the lock, but creating a test alias was supposed to leave production files alone. I discarded that trial and gave each side its own copy-on-write files.

The control passed 0 of 3 captured requests, and the corrected alias passed 3 of 3. With the corrected template, `general` and `general-reasoning` each passed 16 of 16 strict attempts and the separate protocol trial. The correction stayed out of production. I'm comfortable attributing the difference in the matched trial to the template change, but that tells me little about how the model handles tools outside this suite. I'd use a different test to check a nested schema or a full agent session.

![With the same client tool schemas, GPT-OSS passed 0 of 3 matched attempts with the original Ollama template and 3 of 3 with the correction. Both corrected routes passed 16 of 16 in the full suites.]({{ '/assets/img/making-my-notes-useful-again/gpt-oss-tool-trials.png' | relative_url }})

*The first two rows are the matched three-request comparison. The last two are the full strict suites with the corrected template.*

## What was actually running

A route name alone tells me little about what ran in October. I can remap a route in Switchyard without changing what the client asks for. The route file points to an alias, the model inventory and Modelfile record its source and settings, and the lock pins both source and alias digests. The evaluation also records the Ollama version, the Switchyard image ID and the runner settings. That's what lets me check whether a later result used the same setup.

## Capping a recipe run's output

Tool reliability is only part of what I need from these workflows. In a separate recipe-roundup test, the uncapped model calls timed out. A manual run with an output cap identified nine recipes and prepared Markdown for five. Four linked pages were unavailable to the fetcher. I still needed to check the five that came back against what the authors wrote. In Part Three, I follow a lentil salad from a smaller test roundup through that review.
