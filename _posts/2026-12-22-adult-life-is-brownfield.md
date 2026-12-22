---
layout: post
title: Adult Life Is Brownfield
slug: adult-life-is-brownfield
date: 2026-12-22
author: Ryne Andal
categories:
  - personal
  - software-engineering
tags:
  - burnout
  - productivity
  - video-games
  - pillars-of-eternity
excerpt: >-
  I'd spent years getting progressively better at fitting more into my day.
  I was still judging how well I was doing by how much I got done.
  Apparently, this extended to my hobbies.
---

*Spoilers for Pillars of Eternity I and II.*

One of my favorite parts of *Pillars of Eternity II: Deadfire* is getting to ask Eothas what he thinks he's doing.

You've spent the better part of the game following a god around an archipelago as he makes his way to Ukaizo in the body of a gigantic statue. By the time you catch up with him there, he's about to break the Wheel, the cycle of reincarnation. Eothas would like mortals to have more say in their own future, and he's willing to jeopardize their ability to have one in the process.

What's particularly interesting about the Wheel is that it predates the machinery Eothas is about to destroy. The Engwithans, the same civilization that created the gods, built that machinery to regulate a naturally occurring process. More than two thousand years later, the process depends on it. If Eothas destroys the machinery, the natural cycle won't resume on its own.[^wheel]

I have a fair amount of sympathy for what Eothas is trying to accomplish. I'm considerably less enthusiastic about his implementation.

I played *Deadfire* around the time it was released and still periodically find myself thinking about that conversation.

## Do I have time to play anything?

Over the last several years, I've gone through extended periods where I've had little to no interest in *playing* video games. I've remained quite interested in video games throughout that time.

I still follow upcoming releases, watch gameplay footage, read reviews and occasionally buy a game I've been looking forward to playing. Once the kids are in bed and I have some time to myself, I'll sit down at my computer, scroll through a list of games I bought for precisely this reason, close the launcher and go read something.

More recently, quite a bit of that reading has involved Warhammer 40,000 lore, which is an absurd thing to get into if your problem is that you already have too much to keep track of.

I've had variations of this conversation with quite a few people I've worked with. Between work and family, by the time you have an evening to yourself, starting anything can feel like one more thing you have to do.

In my case, I'd been running at what felt like 98% of my limit for quite some time when a couple of emotional bombshells pushed me over the edge. I was exhausted, anxious and having a difficult time motivating myself to do much of anything. The resulting burnout contributed to my decision to move to Spain.

The move gave me an opportunity to change quite a few of the circumstances that had contributed to my burnout. The exhaustion came with me.

I'd spent years getting progressively better at fitting more into my day. Given the number of demands on my time, I'd had very little incentive to question whether I ought to keep doing that.

I was still judging how well I was doing by how much I got done.

Apparently, this extended to my hobbies.

## Adult life is brownfield

One of the things I enjoy about working in an unfamiliar codebase is figuring out why an application still does something long after the original reason for doing it has gone away.

Say I come across a scheduled job that generates a CSV file every night. I dig through the commit history, track down the original ticket and find out we implemented the export for a customer we haven't done business with in years.

As far as I can tell, we could have stopped generating the file when we lost the customer.

Then I find out that a couple of years after the customer left, somebody built an internal reporting application. Conveniently enough, all the data they needed was already available in a CSV file.

Had we stopped generating the file when we lost the customer, the developer writing the reporting application would have had to figure out how to retrieve that data.

Now I get to do it.

That's a fairly typical brownfield problem. I could have a complete history of why we started generating that file and still have no idea who's reading it today.

It's tempting to attribute some of the complexity in an unfamiliar codebase to poor decisions on the part of the original developers. Having been on both ends of that particular assessment, I'm generally interested in what information and resources they had available at the time.

There's a reasonably good chance I'd have implemented something similar under the same circumstances.

It occurred to me that much of adult life is brownfield. By the time I'm in a position to revisit a decision I made ten years ago, I've made any number of subsequent decisions based on it, as have other people. Some of the circumstances I'm working around were there long before I had any say in the matter. Others are the result of decisions I'd probably make again given the information I had at the time.

Suppose I have more work than I can reasonably expect to get done in a week. I figure out which parts I can automate and rearrange my schedule to make better use of the time I have.

I've done this professionally for the better part of fifteen years. I quite enjoy it.

If I turn around and commit the time I've freed up to additional work, I'm now relying on those improvements just to get through the week. If the automation breaks, when am I going to fix it?

I think I'd become quite good at figuring out how to get things done more efficiently. I'd given considerably less thought to how much of my life I'd structured around my continued ability to do so.

When I start looking at the dependencies in my own life, quite a few of them involve people I care about and responsibilities I'd willingly take on again.

I can get to the end of a particularly exhausting week and wish I'd spent more time with my kids. Depending on what I was working on, I'd quite happily have spent another afternoon on that as well. Going through my week an item at a time, I could make a fairly convincing case for adding hours to a schedule I already couldn't sustain.

That complicates the fairly obvious recommendation to start eliminating dependencies.

## Breaking the Wheel

The Engwithans had the option of leaving the natural process of reincarnation alone. By the time Eothas gets to Ukaizo, nobody has that option anymore.

The gods who want to retain control over the Wheel can outlive every generation that asks them to give it up. I think Eothas is banking on mortals figuring out how to cooperate once he's made it a necessity.

My objection to his approach is that the people he's trying to give a say in their own future have about as much say in his decision to break the Wheel as they did in the Engwithans' decision to build the machinery in the first place.

What I find compelling about Albert Camus' argument in *The Rebel* is that the reason you rebel in the first place ought to limit what you're willing to do to win. In refusing to accept a certain kind of treatment, you're asserting that there's something worth defending in other people as well.[^camus]

How do you reconcile that with treating the people alive today as expendable for the benefit of the ones you expect to liberate?

Edmund Burke, in *Reflections on the Revolution in France*, describes society as a partnership among the living, the dead and those yet to be born.[^burke] I think that's a pretty good reason to be careful about dismantling something we've inherited that we don't yet have the means to replace.

I'm also conscious of how convenient that argument is for somebody who benefits from the existing arrangement.

One of the things I enjoy about Warhammer 40,000 is being able to follow the progression of a disaster over several thousand years.

I want the incident report.

The Imperium of Man has spent millennia keeping the Golden Throne running. Doing so requires the regular sacrifice of people with psychic abilities.[^throne] Somebody could give me a perfectly credible account of what would happen if the Throne failed without ever mentioning what happens to any one of the people being taken to it.

In *Deadfire*, I want Eothas to account for the people who'll be hurt if he succeeds. In 40K, I want the Imperium to account for the people it has to hurt every day to keep succeeding.

If I'm going to insist that somebody come up with a viable alternative before dismantling an existing system, I ought to ask how much of their time and resources I've already committed to maintaining it.

## What did I get done?

Nobody's reincarnation is contingent on how I spend an evening.

Of all the decisions I've inherited, though, you'd think I'd have a relatively easy time revisiting one I made myself about what I'd like to do with a couple of hours of free time.

If I've got a couple of hours to work on a project I haven't touched in a while, I want to know how much of that time I'll spend figuring out where I left off.

I go through essentially the same process when deciding whether to play a video game.

How long has it been since I last played? Do I remember what I was doing? How much time am I going to spend reacquainting myself with the controls? Am I actually going to accomplish anything before I need to go to bed?

I can make the prospect feel like work without ever getting past the launcher.

What's peculiar is that I can spend the entire evening reading about the history of the Imperium, thoroughly enjoy myself and still have the impression that I didn't get around to doing what I wanted to do.

Why should the version of me who bought the game get more of a say in how I spend the evening than the one sitting at the computer?

I'm still trying to work out how much of my apparent lack of interest in my hobbies comes down to exhaustion and how much has to do with the way I evaluate the time I spend on them. I suspect there's a fair amount of overlap.

Part of the enjoyment I get out of playing a game like *Deadfire* is spending an inordinate amount of time in a dialogue tree reconsidering an answer I was fairly certain of when I started the conversation.

In the case of Eothas, I'm still reconsidering my answer. I don't know what I'd have wanted him to do about the Wheel. I can appreciate his frustration with the alternatives, and I'd have loved to see what the people he left behind would do with the predicament he'd put them in.

It strikes me as somewhat ridiculous that, given a couple of hours to play, I'd be inclined to hurry through that conversation so I could make some progress.

It's the part of the game I'm still thinking about eight years later.

[^wheel]: *Deadfire* director Josh Sawyer [explains how the Wheel came to depend on the machinery at Ukaizo](https://www.tumblr.com/jesawyer/179141719626/poe1-the-wheel-is-a-naturalmetaphysical).

[^camus]: Albert Camus, *The Rebel*, [“The Rebel”](https://www.thetedkarchive.com/library/albert-camus-the-rebel#toc4) and [“Rebellion and Murder”](https://www.thetedkarchive.com/library/albert-camus-the-rebel#toc43).

[^burke]: Edmund Burke, *Reflections on the Revolution in France*, in *The Works of the Right Honourable Edmund Burke*, [vol. 3, p. 359](https://www.gutenberg.org/cache/epub/15679/pg15679-images.html#Page_359).

[^throne]: Games Workshop describes [how long the sacrifices have continued](https://www.warhammer-community.com/en-gb/articles/y7oihj6s/the-horus-heresy-explained-a-short-history-of-the-warmasters-betrayal/) and [how the Imperium collects psykers to fuel the Golden Throne](https://www.warhammer-community.com/en-gb/articles/TBbxxG5O/the-tithes-episode-2-custodes-dont-ask-twice/).
