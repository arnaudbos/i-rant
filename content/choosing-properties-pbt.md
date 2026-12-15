---
title: Property-Based Testing — A good resource
date: 2026-12-16T00:00:13+02:00
description: A good resource on getting started with Property-Based Testing
parent: blog
categories: ["pbt"]
tags: ["pbt", "tests"]
draft: false
highlight: true
---

Given all the AI-slop one can see nowadays (including the one I'm producing), I've been giving
a few brain cycles to property-based testing (PBT) again lately, if only to reassure myself that
there are still good things remaining to be done.

On my latest work project, I've been using [Kotest](https://kotest.io/docs/proptest/property-based-testing.html) again,
and on a recent side project I've been taking a look at [fast-check](https://fast-check.dev/). Luckily,
after following a few links, I stumbled upon a great write-up that, although not new, I had never come across:

> [Choosing properties for property-based testing](https://fsharpforfunandprofit.com/posts/property-based-testing-2/)  
> (Or, I want to use PBT, but I can never think of any properties to use)

On top of pointing to a [surprisingly difficult to find](https://web.archive.org/web/20231001111203/https://citeseerx.ist.psu.edu/viewdoc/download?rep=rep1&type=pdf&doi=10.1.1.216.282)
Microsoft paper on testing patterns and anti-patterns (to re-read later), it gives very good advices on how
to identify properties to test with PBT, which helps getting started.

Personal favorites include:
* “There and back again”
* “The more things change, the more they stay the same”
* “Solve a smaller problem first”

I'm having a bit more difficulty with “Different paths, same destination”. If seeing commutativity on a diagram is easy, I'm having more trouble identifying it in code.  
And I didn't have the occasion to use (or the insight to identify a case of) “Hard to prove, easy to verify”.

“The test oracle” is hardly to be put inside the category of PBT to me, but I've used it in practice on my latest project (with the help of Claude AI), very useful.

Last, the section on "model-based" testing gave me TLA+ and refinement specifications vibes.

What's more is that the article is part of a series from which the first chapters explain the basics very well,
especially the generators and "shrinkers", and the remaining posts give examples with code of some properties
mentionned above.

In conclusion: a very good resource (just like the rest of the website from what I've seen).
