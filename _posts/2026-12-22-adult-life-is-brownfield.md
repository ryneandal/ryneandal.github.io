---
layout: post
title: Adult Life Is Brownfield
subtitle: On accumulated dependencies, personal agency and the cost of keeping things running.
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
  I'd spent years trying to improve myself, taking on more responsibility and
  getting progressively better at fitting more into my day. I'd given considerably
  less thought to what I was no longer doing as a result.
---

*Spoilers for Pillars of Eternity I and II.*

One of my favorite parts of *Pillars of Eternity II: Deadfire* is getting to ask Eothas, one of the game's gods, what he thinks he's doing.

You spend much of the game following him around an archipelago as he makes his way to Ukaizo in the body of a gigantic statue. By the time you catch up with him there, he's about to break the Wheel, the cycle of reincarnation in the game's setting. Eothas, the god of light, redemption and rebirth, objects to the extent to which the gods control the lives of mortals. He wants mortals to have more say in their own future, and he's willing to jeopardize their ability to have one in the process.[^deadfire]

What piques my interest here is that the Wheel predates the machinery Eothas is about to destroy. The Engwithans, an ancient civilization, built that machinery to regulate a naturally occurring process. Thousands of years later, the process depends on it. Destroying the machinery won't simply restore the natural cycle.[^wheel]

I sympathize with what Eothas is trying to accomplish, but I'm skeptical of his plan. I played *Deadfire* around the time it was released and still periodically find myself thinking about that conversation.

## Do I have time to play anything?

Over the last several years, I've gone through extended periods where I've had little to no interest in *playing* video games. I've remained quite interested in video games throughout that time. It's been frustrating because I recognize the need to spend some of my downtime on hobbies to unwind and de-stress, but I've had a difficult time allowing myself to do so.

I still follow upcoming releases, watch gameplay footage, read reviews and occasionally buy a game I've been looking forward to playing. Once the kids are in bed and I have some time to myself, I'll sit down at my computer, scroll through a list of games I bought for precisely this reason, close the launcher and do something responsible.

I've had discussions with quite a few people I've worked with who've expressed similar sentiments. Between work and family, by the time you have an evening to yourself, even starting something you enjoy can feel like one more item on your to-do list.

In my case, I'd been running at what felt like 98% of my limit for quite some time when a couple of emotional bombshells pushed me over the edge. I was exhausted, anxious and having a difficult time motivating myself to do much of anything. The resulting burnout contributed to my decision to move to Spain.

The move gave me an opportunity to change quite a few of the circumstances that had contributed to my burnout. The exhaustion came with me.

I'd spent years trying to improve myself, taking on more responsibility and getting progressively better at fitting more into my day. These were things I genuinely wanted to do, and for quite some time I considered my ability to accommodate more of them an indication that I was making progress.

I'd given considerably less thought to what I was no longer doing as a result. By the time I burned out, I'd gotten accustomed to operating right up to my limits, with very little room for anything unexpected and increasingly little time for the things I did purely for enjoyment.

## Adult life is brownfield

One of the things I enjoy about software engineering is figuring out why an application still does something long after the original reason for doing it has gone away. It's akin to detective work sometimes, sleuthing through code, documentation and commit history.

For example, suppose I come across a scheduled job that generates a CSV file nightly. I dig through the commit history, track down the original ticket and find out we implemented the export for a customer we haven't done business with in years. As far as I can tell, we could have stopped generating the file when the customer moved on. Then I find out that a couple of years after the customer left, somebody built an internal reporting application, reusing the export because all the data they needed was already available in a CSV file.

Had we stopped generating the file when we lost the customer, the developer writing the reporting application would have had to figure out how to retrieve that data themselves.

In software engineering, we generally distinguish between greenfield development, where we're building something from scratch, and brownfield development, where we're working within an existing system.

My hypothetical is an example of a typical brownfield problem. I could have a complete history of why we started generating that file and still have no idea it's in use by a different department today. The circumstances that necessitated its creation no longer exist, but we've since introduced a dependency elsewhere that necessitates its continued existence.

It's tempting to attribute some of the complexity in an unfamiliar codebase to poor decisions on the part of the original developers. I've been on both sides of that particular assessment over the course of my career. I'm generally more interested in what information and resources the developers had available at the time. Pragmatism is often the driving force behind business decisions, and assigning blame does relatively little to help me understand the problem I'm dealing with today.

There's a reasonably good chance I'd have implemented something similar under the same circumstances.

From this perspective, much of adult life is brownfield. By the time I'm in a position to revisit a decision I made ten years ago, I've made any number of subsequent decisions based on it, as have other people. I see this as a chain of dependencies. Some of my circumstances are the result of decisions made long before I had any say in the matter. Others are the result of decisions I'd probably make again, even with the benefit of hindsight.

More often than not, I have more work than I can reasonably expect to get done in a week. I figure out which parts I can automate and rearrange my schedule to make better use of the time I have. I've done this professionally for the better part of fifteen years. I quite enjoy it.

If I turn around and commit the time I've freed up to additional work, I'm now relying on those automations and optimizations just to get through the week. If the automation breaks, when am I going to fix it? Do I still have the capacity to do the work manually?

I'd adopted much the same approach in my personal life. As I became more capable of managing my existing responsibilities, I took on additional ones. I'd given considerably less thought to how much of my life I'd structured around my continued ability to do so, or how much headroom I'd left myself.

When I start looking at the dependencies in my own life, quite a few of them involve people I care about and responsibilities I'd willingly take on again.

I can get to the end of a particularly exhausting week and wish I'd spent more time with my kids. Depending on what I was working on, I'd quite happily have spent another afternoon on that as well. Going through my week an item at a time, I could make a case for adding hours to a schedule I already couldn't sustain.

That complicates the fairly obvious recommendation to start eliminating dependencies.

## Breaking the Wheel

The Engwithans had the option of leaving the natural process of reincarnation alone. By the time Eothas gets to Ukaizo, nobody has that option anymore.

I think there's a distinction worth making between the things I value in my own life and the way I've organized my life around them. The difficulty is that, given enough time, the former can become quite dependent on the latter.

Edmund Burke, in *Reflections on the Revolution in France*, describes society as a partnership among the living, the dead and those yet to be born.[^burke] I find that a compelling argument for exercising some caution when dismantling something we've inherited that we don't yet have the means to replace. Whatever objections we might have to the decisions of our predecessors, there are people whose circumstances today depend on the consequences of those decisions.

That's largely the basis for my objection to what Eothas is doing. The mortals he's trying to liberate have about as much say in his decision to destroy the Wheel as they did in the Engwithans' decision to build it.

My reading of Albert Camus' argument in *The Rebel* is that the reason you rebel in the first place ought to place some limits on what you're willing to do to succeed. In refusing to accept a certain kind of treatment, you're asserting that there's something worth defending in other people as well.[^camus]

If what Eothas finds objectionable is the extent to which the gods dictate the lives of mortals, how does he reconcile that with making a decision of such consequence on their behalf?

I'm sympathetic to his predicament, though. The other gods have very little incentive to relinquish control over the Wheel, and they can outlive every generation that asks them to. Insisting that mortals develop a viable alternative before destroying the machinery presupposes that they're in a position to do so.

I'm considerably less comfortable with my argument for exercising caution when I apply it to the Imperium of Man in Warhammer 40,000.

The Imperium has spent millennia keeping the Golden Throne running. The machinery sustains the Emperor, whose psychic presence is integral to the Astronomican, a beacon that helps ships navigate between the Imperium's worlds. Maintaining the Throne requires the regular sacrifice of people with psychic abilities.[^throne] Somebody could give me a perfectly credible account of what would happen if the Throne failed without ever considering what happens to any one of the people being taken to it.

I find it increasingly difficult to distinguish what the Imperium needs to survive from what it needs to keep operating in its current form.

In *Deadfire*, I want Eothas to account for the people who'll be hurt if he succeeds. In 40K, I want the Imperium to account for the people it has to hurt every day to keep succeeding.

If I'm going to insist that somebody develop a viable alternative before dismantling an existing system, I ought to give some consideration to whether maintaining that system leaves them with the time and resources necessary to develop one.

Much of the time and energy I'd need to make meaningful changes to my own circumstances is already committed to the things I'd like to keep doing.

I don't necessarily want fewer responsibilities. I'd quite like to have some latitude in how I go about fulfilling them, and enough time and energy left over to do things for reasons other than fulfilling them.

There's also something worth considering in Camus' argument about the relationship between the things we value and what we're willing to do in pursuit of them. Much of the effort I've put into improving myself over the years was predicated on the assumption that doing so would improve my quality of life. I'm not sure how frequently I've stopped to assess that beyond considering how much more I've become capable of doing.

## What did I get done?

Thankfully, nobody's reincarnation is contingent on how I spend an evening. With everything else going on in my life, I've found it increasingly difficult to set my responsibilities aside and spend a couple of hours doing something purely for enjoyment.

If I'm picking up a project I haven't touched in a while, I want to know how much time I'll spend figuring out where I left off and how much progress I can reasonably expect to make in a couple of hours. I go through essentially the same process when deciding whether to play a video game.

How long has it been since I last played? Do I remember what I was doing? How much time am I going to spend reacquainting myself with the controls? Am I actually going to have much time to enjoy myself before I need to go to bed?

I can make the prospect feel like work without ever getting past the launcher.

There's a certain amount of cognitive overhead involved in getting back into a hobby I've neglected for a while. Under other circumstances, I wouldn't give it much thought. When I'm already exhausted and struggling with decision fatigue, the prospect of reacquainting myself with something I haven't done in months can feel insurmountable.

Outstanding to-do list items for work, home and family compound the issue and introduce a measure of guilt. Quite a few of the things I haven't gotten around to are still occupying my thoughts when I sit down to play.

It's often easier to reengage with something I've already spent much of the day thinking about than it is to disengage from it and get sufficiently invested in something else. There's also some degree of immediate gratification in having one fewer thing to worry about before I go to bed.

It's a fairly easy cycle to get into. I spend what little energy I have left addressing some of my outstanding responsibilities rather than doing something to recuperate. I get to the following evening with even less energy and invariably face much the same decision.

Even on evenings when I do manage to spend a couple of hours playing something I enjoy, I haven't necessarily managed to disengage from everything else. The things I was worried about before I started playing are still there when I finish. Between the stress, guilt and fatigue, I can quite enjoy playing something without finding the experience particularly relaxing.

What's peculiar is that I can spend the entire evening reading about 40K lore, enjoy myself and still have the impression that I didn't get around to doing what I wanted to do.

Why should the version of me who bought the game get more of a say in how I spend the evening than the one sitting at the computer?

I'd certainly like to have more time for my hobbies, but having more time wouldn't necessarily change how I go about deciding what to do with it. I've spent years gauging how well I've made use of my time by what I've managed to accomplish. That's a perfectly reasonable consideration when I've got work to get done.

Having experienced the worst of burnout, I'm realizing that I need to exercise some of the same judgment in managing my personal life that I do when estimating a software project. I need to account for the technical debt I've accrued in how I manage my time, leave myself some headroom for the things I haven't anticipated and deliberately set aside time to recuperate.

There's some irony in having to treat recuperation as an important item on my to-do list. I think the distinction worth making is that I'm prioritizing setting aside the time, not necessarily accomplishing anything with it.

I'm still trying to work out how much of my apparent lack of interest in my hobbies comes down to exhaustion and how much has to do with the way I've been prioritizing and evaluating the time I spend on them. I suspect there's a fair amount of overlap.

Much of the enjoyment I get out of playing a game like *Deadfire* comes from spending an inordinate amount of time in a dialogue tree considering the moral and philosophical implications of an answer, and seeing how much that introspection influences my subsequent decisions. It's something I particularly appreciate about Obsidian's narrative-heavy CRPGs.

In the case of Eothas, I'm still reconsidering my answer. I don't know what I'd have wanted him to do about the Wheel. I can appreciate his frustration with the alternatives, and I'd love to see what the people he left behind do with the predicament he's put them in.

It strikes me as somewhat ridiculous that, given a couple of hours to play *Deadfire* again, I'd probably be inclined to hurry through that conversation so I could make some progress.

It's the part of the game I'm still thinking about eight years later.

[^deadfire]: Obsidian Entertainment, [*Pillars of Eternity II: Deadfire*](https://www.obsidian.net/games/pillars-of-eternity-ii-deadfire/) (2018), particularly the conversations with Eothas in the quests “He Waits in Fire” and “The City Lost to Time.” See also Obsidian's [official character introductions](https://forums.obsidian.net/topic/96803-critical-role-meet-pillars-of-eternity-ii-deadfire/).

[^wheel]: Alex Scokel, Obsidian Entertainment, [forum response explaining the natural cycle and the Engwithan machinery](https://forums.obsidian.net/topic/103559-dev-stream-on-thursday-71218-at-11-am-pdt-with-alex-scokel/page/2/) (July 17, 2018).

[^burke]: Edmund Burke, [*Reflections on the Revolution in France*](https://www.gutenberg.org/cache/epub/15679/pg15679-images.html) (1790), in *The Works of the Right Honourable Edmund Burke*, vol. 3.

[^camus]: Albert Camus, [*The Rebel: An Essay on Man in Revolt*](https://www.penguinrandomhouse.com/books/23475/the-rebel-by-albert-camus/9780679733843/) (1951), translated by Anthony Bower, Vintage (1992), especially Part One, “The Rebel,” and the “Rebellion and Murder” section of Part Five. For additional context, see the [Stanford Encyclopedia of Philosophy entry on Albert Camus](https://plato.stanford.edu/entries/camus/).

[^throne]: Games Workshop, [“Unpack the Conspiracies of the Vaults of Terra with a Special Edition Box Set”](https://www.warhammer-community.com/en-gb/articles/Fo3yEHqF/unpack-the-conspiracies-of-the-vaults-of-terra-with-a-special-edition-box-set/) (November 22, 2023); [*Warhammer 40,000*, “The 41st Millennium,” p. 12](https://warhammer40000.com/games/wp-content/uploads/sites/2/2021/08/0Yw56ts8yOI2YO4I.pdf#page=12); and [“The Tithes Episode 2: Custodes Don't Ask Twice”](https://www.warhammer-community.com/en-gb/articles/TBbxxG5O/the-tithes-episode-2-custodes-dont-ask-twice/) (September 4, 2024).
