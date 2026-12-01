---
draft: false
title: "Why I built my own app to manage my AI coding agents"
slug: "/built-app-manage-ai-coding-agents/"
description: "I built Seshboard to run Claude Code, Copilot and other AI coding agents in one window. Here's why, from multiple accounts to focus mode."
date: "2026-12-01T11:47:49.796Z"
lastmod: "2026-12-01T11:47:50.629Z"
preview: "/social/b68bff0b-2256-44cb-8f01-249b2ce7d670.png"
comments: true
tags:
  - "Claude"
  - "GitHub Copilot"
  - "Claude Code"
  - "AI"
  - "Productivity"
---

Earlier this year, my desk looked like this: a terminal with five Claude Code sessions, GitHub Copilot in VS Code, a browser full of pull requests, and my phone next to it, in case one of the agents needed me. I was busy all day, but at the end of the day, I wasn't sure what I had finished.

I decided to build my own solution. That became [Seshboard](https://seshboard.app), a free and open-source app for Mac, Windows and Linux that runs all my AI coding sessions in one window. This is the story of why I built it, in seven parts.

## My Claude accounts in one place

I have a couple of Claude accounts, one for my personal projects and one for work. In the terminal, I kept switching between them, and I must admit, more than once I started a session on the wrong account, just because I used the wrong alias.

> Another downside of having multiple accounts, is that the Claude Desktop app only supports one account, so the app wasn't an option for me.

In Seshboard, each account is a profile, and each project knows which profile it belongs to. A session in one of my work projects starts with my work Claude account. I open the app and pick the project, and I don't think about which account I'm on anymore.

## All my AI agents side by side

Claude Code isn't the only agent I use. I use GitHub Copilot a lot too, and I wanted one app for both, with all my Claude profiles in it.
Seshboard runs Claude Code, GitHub Copilot, OpenAI Codex and Google Antigravity, with the logins you already have. The app itself doesn't require any login, it only uses the CLI tools and their SDKs, which is allowed by the AI tools guidelines.

Claude Code has the most complete support, but the others work in the same app, so I mix them. For instance, I let Claude do the work, and once it's done, I let Copilot review it.

## One tool to rule them all

My biggest problem was context switching. I opened a pull request in the browser, read the comments, and went back to my AI tool to tell it what to do. At least, that was the plan. Once I was in the browser, I saw another tab, started another task, and lost track of what I was doing in the first place.

Now I open the pull request from the session itself. The changes, the terminal and a browser sit next to the conversation. You can read the code and edit it without leaving the app, so I stay with the task I'm working on.

## Canvases for the features only I need

While building Seshboard, I had a long list of features I wanted for myself. A dashboard with my pull requests was one of them. My first thought was to put it in the product. Then I realised you probably want yours to work differently than mine.

That's why I added canvases. A canvas is a small web app that lives inside Seshboard, for one project or for the whole app. You ask the agent for one, and it builds it for you. It's a new beta feature, so expect some rough edges, but I already use it every day. 

I built:

- a dashboard with my pull requests;

{{< caption-new "/uploads/2026/12/pr-dashboard-seshboard.jpg" "PR dashboard in Seshboard via the canvas featurea"  "data:image/jpeg;base64,/9j/2wBDAAYEBQYFBAYGBQYHBwYIChAKCgkJChQODwwQFxQYGBcUFhYaHSUfGhsjHBYWICwgIyYnKSopGR8tMC0oMCUoKSj/2wBDAQcHBwoIChMKChMoGhYaKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCj/wAARCAAGAAoDASIAAhEBAxEB/8QAFgABAQEAAAAAAAAAAAAAAAAAAAMI/8QAGxABAAMAAwEAAAAAAAAAAAAAAQACAwQScZH/xAAVAQEBAAAAAAAAAAAAAAAAAAABAv/EABgRAAIDAAAAAAAAAAAAAAAAAAACAyEx/9oADAMBAAIRAxEAPwDSXA2bY1Wyvkq73FO78IiRLWCp/9k=" "2000" "1250" >}}

- an overview of my blog content;

{{< caption-new "/uploads/2026/12/blog-content-seshboard.jpg" "Blog content overview in Seshboard via the canvas feature"  "data:image/jpeg;base64,/9j/2wBDAAYEBQYFBAYGBQYHBwYIChAKCgkJChQODwwQFxQYGBcUFhYaHSUfGhsjHBYWICwgIyYnKSopGR8tMC0oMCUoKSj/2wBDAQcHBwoIChMKChMoGhYaKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCj/wAARCAAGAAoDASIAAhEBAxEB/8QAFgABAQEAAAAAAAAAAAAAAAAAAAQG/8QAJhAAAQIEAwkAAAAAAAAAAAAAAQIEAAMFEQYSIRMVFiIxQVNxkf/EABQBAQAAAAAAAAAAAAAAAAAAAAH/xAAUEQEAAAAAAAAAAAAAAAAAAAAA/9oADAMBAAIRAxEAPwDZoxs7lqRL4lqRAITrRm2vMR5PXy/eKW+KNo3lLXV3a1KSCVbobC5I62z6QhAX/9k=" "2000" "1250" >}}

- an overview of the slides for the presentations I give.

{{< caption-new "/uploads/2026/12/slides-overview-seshboard.jpg" "Demo Time slides overview in Seshboard via the canvas featurea"  "data:image/jpeg;base64,/9j/2wBDAAYEBQYFBAYGBQYHBwYIChAKCgkJChQODwwQFxQYGBcUFhYaHSUfGhsjHBYWICwgIyYnKSopGR8tMC0oMCUoKSj/2wBDAQcHBwoIChMKChMoGhYaKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCj/wAARCAAGAAoDASIAAhEBAxEB/8QAFgABAQEAAAAAAAAAAAAAAAAAAAYH/8QAIxAAAQQBAgcBAAAAAAAAAAAAAQIDBAUAMUEGERIhIiOU0v/EABUBAQEAAAAAAAAAAAAAAAAAAAAB/8QAFBEBAAAAAAAAAAAAAAAAAAAAAP/aAAwDAQACEQMRAD8AvaCJWIMd+3mXT7g6guOh71HUJ8gUq05HbuN80wcHUoAAYk/Y/wDvGMo//9k=" "2000" "1250" >}}

## Working from my other machines and my phone

At home, I have a second machine that runs AI sessions. I used Claude Code's remote control for it, and don't get me wrong, it worked nicely. But I had to start remote control for every project, one by one. Each time I added a project, I forgot to do it, and I couldn't reach that session when I needed it.

In Seshboard, you make the whole app available remotely, once. Seshboard has no sign-in service of its own. You pick how to connect: Tailscale, a Cloudflare tunnel or ngrok. Everything is encrypted from your device to your computer, so the tunnel can't read what goes through it.
Now I use one Seshboard for my laptop and my remote machines. I can also open the sessions on my phone, approve what an agent asks, and send the next prompt from the couch, or during a coffee stop on the bike.

## Focus mode

Focus is something I love to have, but I lose it fast with AI. Every running session is an open loop in my head, and I work best with only a few of them.

In my experience, once I have more than three sessions going, my productivity drops. I keep jumping between them and lose focus on all of them. So I created a focus mode. You set a limit on the number of sessions you allow yourself. When all of them are in use, the next one goes into a queue, and it starts once a slot is free.

## Knowing what I did this week

I open the Activity view at the end of every week. It shows my sessions, commits and pull requests per day or per week, and the time I spent per project. It also makes me aware of how much I used AI that week.

## Try it

Seshboard uses the agents you already have, so there's nothing new to sign in to. You can download it from [seshboard.app](https://seshboard.app/), and the source is on [GitHub](https://github.com/estruyf/seshboard).
I'm building it here in Belgium, and I'd love to see more Belgian teams use it. If your team works with AI coding agents, send me a message. I'm happy to show it to you, in person or online.