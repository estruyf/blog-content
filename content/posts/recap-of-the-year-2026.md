---
title: "Reflecting on 2026: The year I stopped opening VS Code"
longTitle: ""
customField: ""
slug: "/reflecting-2026-year-stopped-opening-code/"
description: "My 2026 recap: how I went from coding with AI to managing agents, launched Seshboard, talked about the AI chaos beast, and had my best year on the bike."
date: "2026-12-18T13:20:36.637Z"
lastmod: "2026-12-18T13:20:37.483Z"
preview: "/social/b66fcf33-6eb3-4e1e-8043-e4f7538e571e.png"
draft: false
comments: true
tags:
  - "personal"
  - "recap"
  - "AI"
  - "Claude Code"
  - "VSCode"
  - "cycling"
type: "post"
---

2026 was the year I stopped using VS Code for development. That still sounds strange to me, as two of my biggest projects, [Front Matter CMS](https://frontmatter.codes) and [Demo Time](https://demotime.show), are VS Code extensions. But it says a lot about how much has changed in twelve months.

In January, AI was my assistant. By September, I was more of a project manager for a team of agents. By December, I was giving talks about the chaos those agents create in my head. In between, I had my best year on the bike.

{{< caption-new "/uploads/2026/12/back-on-the-ventoux.webp" "A new year, to the top again"  "data:image/jpeg;base64,UklGRooAAABXRUJQVlA4IH4AAACwAgCdASoKAA0AAUAmJbACdEf/sIAtILcU4e/BSwAAy0ahBa8X/g55GUDPfBHFfk8KwzGxUnyL2ss2cyR2UlIPmWDzHQp7yEtxW36tDHc4Fko6seD8YgekwLUj4veuyh+f/wZ1RXVfzEOcYKR5f+Yx8X/fqQB/kzAXNS1I0AA=" "1200" "1600" >}}

## Highlights of 2026

- **Best cycling year**: On track for at least **16,500 km** by year-end, with **76,000 m** of climbing already, including the **Schleck GranFondo** and the **Tour des Grands Cols Alpes** (781 km and 18,369 m in 7 days).
- **Launching [Seshboard](https://seshboard.app)**: A free and open-source app to run all my AI coding sessions in one window, on all my devices.
- **From VS Code to agents**: I moved from GitHub Copilot in the editor to the Copilot CLI, and from there to Claude Code.
- **The AI chaos beast**: My most personal blog post of the year became a talk I gave at CollabDays Belgium, PowerAddictsNL Live and ESPC.
- **npm keeps growing**: [@estruyf/github-actions-reporter](https://www.npmjs.com/package/@estruyf/github-actions-reporter) passed **12 million** downloads this year alone.
- **Visitor Badge**: More than **35 million** badges generated this year, **155 million** in total.
- **Recognition**: Renewed as Microsoft MVP, GitHub Star, and Google Developer Expert.
- **Speaking**: **11** sessions, from Techorama Belgium to ESPC in Amsterdam.

## 2026 in numbers

- **7,421** GitHub commits (5,378 last year), with October as my best month
- **67** days in a row with commits as my longest streak
- **7,901** GitHub stars across my repositories
- **63** new repositories created (46 last year)
- **20** blog posts published
- **11** speaking sessions, podcasts and shows
- At least **16,500** kilometers expected by year-end (13,147 in 2025) and **76,000** meters of elevation so far (39,875 in 2025)
- **35,006,752** badges generated with the [Visitor Badge](https://visitorbadge.io/) service (155,006,752 in total)
- **88,412** Front Matter CMS installs and **2,554** GitHub stars
- **31,537** Demo Time installs

{{< caption-new "/uploads/2026/12/git-wrapped-2026.webp" "My 2026 on GitHub: 7,421 commits, a 67-day streak, and mostly TypeScript"  "data:image/jpeg;base64,UklGRkQAAABXRUJQVlA4IDgAAADQAQCdASoKAAgABUB8JaAC7AD0gN1IAAD+6kaX+64pjreZlnhaynF/X+DIB8YpV8q0n4TXzGiQAA==" "1440" "1080" >}}

## The year AI changed every month

At the beginning of the year, I started a diary to track how AI evolves over the year. The idea was to look back on it in December and see how much changed. I kept it up for a while:

- **January**: AI was still my assistant. I built [Ghostwriter](https://www.eliostruyf.com/exploring-github-copilot-sdk-building-ghostwriter-app/) with the GitHub Copilot SDK. Idea, build, release, next.
- **February**: I [stopped typing and started talking](https://www.eliostruyf.com/stop-typing-start-talking/). Almost everything I do on my computer now starts with my voice. I also started to worry about what AI means for [indie developers and open source](https://www.eliostruyf.com/killing-indie-development-with-ai/), when anyone can clone an app with a single prompt.
- **March**: GitHub Copilot CLI [became generally available on February 25](https://github.blog/changelog/2026-02-25-github-copilot-cli-is-now-generally-available/). In March, it became [my go-to for the heavy lifting](https://www.eliostruyf.com/github-copilot-cli-heavy-lifting/).
- **April and May**: The plans changed. Opus disappeared from the Copilot Pro plans, and the multiplier on Opus went from x7.5 to x27, and back to x15. With older models, I had to guide AI more again.
- **June**: GitHub Copilot moved to [metered billing](https://www.eliostruyf.com/metered-billing-github-copilot-shift/). My usage preview showed I would pay over €600 extra per month. It made me, and a lot of other developers, think about our usage for the first time, and also a lot of developers switched to alternative AI coding tools.
- **July**: I started using Claude Code more and more. In the beginning, I just wanted to experiment and see how well it could understand my intentions and assist with coding tasks. Over time, I started to like it more and more, and I just stuck with it.
- **August**: I stopped reviewing every line of code. The agents did the heavy lifting, and I only stepped in when needed.
- **September**: I noticed I didn't touch the code anymore. I had become a project manager, overseeing agents instead of writing code.

And then the diary stopped. Not because nothing happened, but because too much happened, too fast. Each week brought something new, but also in my head things changed constantly. Keeping a monthly log of it felt pointless when it was outdated by the time I wrote it down.

## The year I stopped using VS Code

Don't get me wrong, I still use VS Code. I write my blog posts with Front Matter CMS, and I present with Demo Time. What changed is that I don't use it for development anymore.

The reason is Claude. In the beginning, I used the GitHub Copilot extension in VS Code, over time that became the Claude extension in VS Code. When I got a Claude subscription from Involv, I suddenly had two accounts, and I had to find a way to make them work on the same device. That is when I started building an app called Switchboard, which later became [Seshboard](https://seshboard.app).

> In case you are wondering about the name change: I needed a domain name that was available. 😅

Since I've been using Seshboard, I only open VS Code for two things: writing a new blog post, or giving a presentation.

Looking back, I think I stopped being a "developer" somewhere in June. That is the point where I hardly touched code anymore. The models became so good, and the memory in the tools means they get to know you better and better: what you want, and how you want it.

{{< caption-new "/uploads/2026/12/chaos-slide-not-bottleneck.webp" "Slide from my AI chaos beast talk: Writing code is no longer the bottleneck. My brain is."  "data:image/jpeg;base64,UklGRiwAAABXRUJQVlA4ICAAAABQAQCdASoKAAYABUB8JZwABDOAAP7vWhA3LK6YsUAAAA==" "1600" "900" >}}

So what am I now? An AI engineer, which is basically a project manager for agents. Some people call it a "meat proxy", but that sells it short. The agents write the code, but the creativity and the ideas still come from me.

## The AI chaos beast in my head

In June, I wrote [Is AI taking the joy out of coding, or am I giving it away?](https://www.eliostruyf.com/ai-taking-joy-out-of-coding-or-giving-it-away/). The puzzles I used to love solving were still there; I just handed them over to an agent.

{{< caption-new "/uploads/2026/12/chaos-slide-joy-quote.webp" "Slide from my AI chaos beast talk: I don&#39;t enjoy being a developer anymore since AI arrived."  "data:image/jpeg;base64,UklGRi4AAABXRUJQVlA4ICIAAABQAQCdASoKAAYABUB8JZwABDOAAP7vWhA3LLCEb+ZLqKAA" "1600" "900" >}}

Three months later, after two weeks on the bike, I realised I was giving away my focus too. I wrote about it in [The AI chaos beast in your head](https://www.eliostruyf.com/ai-chaos-beast-head/). There were no notes anymore, only agents. It was quicker to spin up an agent than to write an idea down, and with four or five agents running, my energy was gone by 15:00.

That post became a talk, which I gave at CollabDays Belgium, PowerAddictsNL Live and ESPC. Across the three events, [60% of respondents](https://www.eliostruyf.com/productive-tired-rooms-answer/) said they felt "productive but tired" after a day of working with AI. It was good to know I wasn't the only one.

{{< caption-new "/uploads/2026/12/chaos-slide-fast-is-fine.webp" "Slide from my AI chaos beast talk: Fast is fine. Stopping is a skill."  "data:image/jpeg;base64,UklGRioAAABXRUJQVlA4IB4AAABQAQCdASoKAAYABUB8JZwABDOAAP7vWg2a0dwoAAA=" "1600" "900" >}}

### What will the future bring?

The developer job as it was is over, and it won't come back. Some people are going through an identity crisis right now, and I feel for them. It's a hard time. We all need to find what gives us energy again in a job we used to love, but can't do the way we used to anymore.

{{< caption-new "/uploads/2026/12/chaos-slide-hired-to-solve.webp" "Slide from my AI chaos beast talk: Software developers are hired to solve problems and build products."  "data:image/jpeg;base64,UklGRi4AAABXRUJQVlA4ICIAAAAwAQCdASoKAAYABUB8JZwAA3AA/u9aEDcssIRv5kvIoAAA" "1600" "900" >}}

We also need to find our own way to set boundaries and to cope with all the balls we're juggling: the sessions, the agents, the remote machines. The tools won't do that for us. That's something we have to do ourselves.

{{< caption-new "/uploads/2026/12/chaos-slide-boundaries.webp" "Slide from my AI chaos beast talk: The work used to set the boundaries. Now we have to set them ourselves."  "data:image/jpeg;base64,UklGRi4AAABXRUJQVlA4ICIAAACwAQCdASoKAAYABUB8JZwAAup3q/4AAP7kRrkFGrIHAAAA" "1600" "900" >}}

And the models keep getting better. Part of me is afraid that we'll lose the human in the loop more and more, until we don't even have to think anymore. That's why we need to cherish our ideas, and the things that make us human.

## Speaking

This year, I gave **11** sessions, talks and shows. The topics followed my own journey with AI: from testing with AI at the European AI and Cloud Summit and Techorama, to WebMCP in SharePoint Framework on the Microsoft 365 Community Call, to the AI chaos beast at the end of the year.

- **Studio REKLAM**: From failing demos to a product
- **devtools.fm**: Front Matter CMS and Demo Time
- **European AI and Cloud Summit**: Testing smarter: Bringing AI into your E2E testing workflows
- **Techorama Belgium** (3 sessions): Testing smarter with AI, From idea to prompt to production-ready code, and Let the spec speak: Building intelligent tests with Gherkin and Playwright
- **Microsoft 365 & Power Platform Community Call**: WebMCP in SharePoint Framework
- **CollabDays Belgium**, **PowerAddictsNL Live**, and **ESPC**: The AI chaos beast in my head
- **ESPC**: Round table: Our 8-hour workday wasn't built for +5 agents

{{< caption-new "/uploads/2026/12/espc-speaking-ai-chaos-beast.webp" "Speaking about the AI chaos beast in my head at ESPC in Amsterdam"  "data:image/jpeg;base64,UklGRoQAAABXRUJQVlA4IHgAAADwAQCdASoKAAcAAUAmJaACdAELVc+mkAAA/vrlXI9MZD7TLC6qncmyS/7Xhfrrwtd7/jndZms7cnnLEdUu6U/hFRp30VT+1pJZRJvVexhhzy8px698X1H+AwpuuhM16BOw6lQvlEL7uP5Q32+oP3wnBH/iO8tHugA=" "2048" "1365" >}}

I was also renewed as Microsoft MVP, GitHub Star, and Google Developer Expert. Thank you to everyone who makes these programs possible. 🙏

## Seshboard: one tool on all my devices

Earlier this year, my desk had a terminal with five Claude Code sessions, GitHub Copilot in VS Code, a browser full of pull requests, and my phone next to it. I was busy all day, but I didn't know what I had finished.

So I built [Seshboard](https://seshboard.app), a free and open-source app for Mac, Windows and Linux. It runs Claude Code, GitHub Copilot, OpenAI Codex and Google Antigravity side by side, with all my Claude accounts in one place. Pull requests, changes, a terminal and a browser sit next to the conversation, and canvases let me build the small dashboards only I need. I wrote the full story in [Why I built my own app to manage my AI coding agents](https://www.eliostruyf.com/built-app-manage-ai-coding-agents/).

Today, it is the only tool I use. It runs on my laptop, on my machine at home, and I can reach it from my phone.

I started the repository in October. By December 18, I'd shipped [**33 stable releases** and **128 prereleases**](https://github.com/estruyf/seshboard/releases). Across all those versions, GitHub recorded **2,149 downloads** of the app, including updates.

## Front Matter CMS, Demo Time and EngageTime

Last year, I ended my recap with big plans for my projects. Not all of them turned out the way I expected.

### Front Matter CMS

[Front Matter CMS](https://frontmatter.codes) had been in maintenance mode for a while. It was running stable, so there was no need to push. This year, I found some energy for it again, and with AI, adding new features became a lot easier. Front Matter got five feature releases in 2026, with things like:

- a content health check with readability scoring, link checks and freshness warnings;
- pasting images directly into Markdown files;
- Git-friendly database files that merge line by line;
- a new insights dashboard with an overview of your content over time;
- safer custom scripts, without passing values through a shell.

Front Matter CMS is now at **88,412** installs and **2,554** GitHub stars.

### Demo Time

For [Demo Time](https://demotime.show), I wanted to build a sustainable ecosystem around it. I tried, with Pro features for GitHub Sponsors in version 2.0, but I haven't found the right way yet. The extension is still there, it's still free, and it's still being used.

It did get a lot of love this year: version 2.0 with the new Play, Act, Scene and Move naming, recording a demo flow instead of writing it by hand, a preflight check that finds broken moves before you're on stage, scene checkpoints, drawing on slides, and animated code changes. Demo Time is now at **31,537** installs, up from 26,000 last year.

### EngageTime

The plan was to start selling [EngageTime](https://engagetime.live) to events and speakers. I put work into it, and at the end of 2025, I was in contact with someone to take it further. But in the end, things turned out differently. That person found another job, and we went our separate ways. I didn't continue, but the platform still exists, and people are still using it.

## Visitor Badge

We started the year at 120 million badges. Today, the counter is at **155,006,752**, so just over 35 million badges were generated in 2026.

That is less than last year, and that's on purpose. At the beginning of the year, some people were abusing the service, so I implemented a new system with rate limiting. Thanks to Cloudflare, which makes it easy to limit the number of calls per IP.

- 2022 - **4M** badges generated (first year)
- 2023 - **11M** badges generated
- 2024 - **>60M** badges generated
- 2025 - **50M** badges generated
- 2026 - **~35M** badges generated

## npm packages

My npm packages keep growing, even the ones I don't touch much anymore. These are the downloads for 2026 (until December 17):

| Package | 2026 downloads |
| --- | --- |
| [@estruyf/github-actions-reporter](https://www.npmjs.com/package/@estruyf/github-actions-reporter) | 12,255,521 |
| [playwright-msteams-reporter](https://www.npmjs.com/package/playwright-msteams-reporter) | 545,372 |
| [spfx-navigation](https://www.npmjs.com/package/spfx-navigation) | 126,305 |
| [@estruyf/vscode](https://www.npmjs.com/package/@estruyf/vscode) | 102,979 |
| [playwright-mail-reporter](https://www.npmjs.com/package/playwright-mail-reporter) | 98,500 |
| [playwright-m365-helpers](https://www.npmjs.com/package/playwright-m365-helpers) | 24,782 |

The GitHub Actions reporter for Playwright went from around 810,000 downloads in January to more than 1.25 million in November.

## Side projects

With agents, side projects go from idea to release in days. I built a lot of them this year, but these are the ones I still use:

- [Ghostwriter app](https://github.com/estruyf/ghostwriter-app) and the [Ghostwriter for VS Code](https://www.eliostruyf.com/ghostwriter-code-ai-interviewer-editor/) extension
- [VoiceSnippets](https://github.com/estruyf/VoiceSnippets), to [control my Mac with a 3-button voice setup](https://www.eliostruyf.com/control-mac-3-button-voice-setup/)
- [Cycling plan coach](https://github.com/estruyf/skill-cycling-plan-coach), a Claude skill that builds my training week with Strava data
- [Tideline](https://estruyf.github.io/tideline/), which keeps my Downloads folder tidy by filing older downloads into folders named for the day they arrived
- [Worklog](https://github.com/estruyf/worklog-web), a GitHub-backed timesheet manager where Markdown is the source of truth, with a CLI and a browser extension to log work from a GitHub issue or a Productive task
- [Teleport](https://github.com/estruyf/teleport), to use the apps of another Mac as if they were running on the one I'm working on

As I wrote in February, I keep asking myself if every idea is worth building. A lot of these apps I use daily, but they will never become big, because everyone builds their own now.

## My best cycling year

Last year, I wrote that I would ride the Tour des Grands Cols Alpes in memory of a friend who passed away from cancer. Yves rode it in 2022, and this year, his wife joined us. From January on, I lived towards that week.

With 213 rides and 76,000 meters of climbing so far, 2026 is already my best year on the bike. I'm on track to finish the year with at least 16,500 km, up more than 25% from last year. I've already done almost twice as much climbing as last year. September alone was good for 24,389 meters.

This year, I also [built my own AI cycling coach](https://www.eliostruyf.com/building-ai-cycling-coach-claude-strava/) with Claude and Strava. It helps me plan my training each week and get stronger on the bike.

### Seven days, 781km and 18,369 meters

The two weeks in France were simply amazing. I would go back instantly if I could. But it was hard, physically and mentally. I suffered with my back, but I didn't give up.

My toughest moment was on the Cime de la Bonette (2,802m), a long climb after two other climbs that day (you can read more about the route on [tourdesalpes.eliostruyf.com](https://tourdesalpes.eliostruyf.com/)). My back seized up while I was cycling. I had to stop, stretch, and continue. I think I had already stopped for the second time when Yves' wife asked me if everything was fine. There was no power left in my legs, and I broke.

I started thinking about Yves. He suffered more, and he didn't give up. I looked at the sticker on my handlebar:

> Suffering is only temporary. Giving up lasts forever.

I made it to the top.

{{< caption-new "/uploads/2026/12/cime-de-la-bonette.webp" "To the top of the Bonette"  "data:image/jpeg;base64,UklGRoQAAABXRUJQVlA4IHgAAABQAgCdASoKAAsAAUAmJbACdAYuv2WN06N+klAA/qanfAQlmDIfLU9ziIVKgKTJcFrFStP1c9IaMVP98fj/2Kltc2tlvcI21gfXzSKTH1cPWIndrnjxyxNwfFIP/jJVvH8wHGY+N/KVoE9L+3dsfbXg59v5AuNk0AA=" "1060" "1114" >}}

The day after, the same thing happened with my back, and I found a stupid solution: I put a water bottle in the back of my pants. The strength came back in my legs. I used the same trick on Mont Ventoux, the last climb on day seven, and rode my fastest time up. Me and a water bottle in my pants. I know, not the most sexy picture. 😅

Yves, this one was for you. 💫

## Looking forward to 2027

On the bike, the plan is to ride more Gran Fondos. I already signed up for:

- **GF Belgium**
- **GF Schleck**, and this time not in the leisure ride
- a training camp in **Calpe, Spain**, in February, as I joined [GranFondoTeam.be](https://granfondoteam.be)

And most likely, I'll go back to the Ventoux. I just love being there and cycling around it.

Job-wise, I'm not sure what 2027 will bring. Things are going fast, and we'll see what companies like Anthropic and OpenAI come up with next. I'm looking forward to it, and I hope it's good.

Happy New Year! 🎆
