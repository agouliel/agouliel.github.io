---
layout: post
title:  "Take Your Agentic Sessions Everywhere"
date:   2026-12-29 19:21:59 +0200
categories: agents
---
*(this post is written 100% by a human - me)*


If you haven’t been living under a rock, you know that agentic AI has taken software development by storm in 2026.

You will also know that the two holy grails of agentic development are the following:
1. Local models
2. Portable agentic sessions

This first is obviously very important, and will keep increasing in importance as frontier models get more expensive. However, substantial hardware is still needed to experiment with local models, so I don’t have any meaningful experience with this yet.

The second point though, is already here. It’s something I face every day (at my job and personal projects), so I wanted to share how I tackle this problem.

First my setup:
1. Work machine #1: Mac mini M4
2. Work machine #2: Citrix VDI with Windows 11 (remote desktop from the Mac mini)
3. Personal laptop: MacBook Pro M5 (I also use it for work)
4. Home server: Mac mini M1
5. VPS: Hetzner (Ubuntu)

Agents that I use:
1. Claude Code
2. Copilot CLI
3. I have also tried `pi` and `FreeHand`
4. (I will not mention here personal assistants like `Clawdbot`, `Muse` and `Hermes`, as these usually handle quite different use cases)

As you can see, I am using a multitude of machines and agents, so I frequently need a way to transfer sessions between them.

Here’s what I have tried and what I currently use:

## 1. Text files
My initial approach was caveman-worthy: I kept a text file of all sessions per project and per issue. (Claude Code and Copilot CLI give a unique UUID to each session.) For example, I was keeping records like below:
```
Project A
Issue #1
claude --resume 18a21edb-5dea-4694-8fd5-d2cb21ebb4f0 - Mac mini
copilot --resume=d53085da-df0f-4318-9cee-21ed206391f0 - MacBook Pro
```
At some point, I introduced an automation (via `CLAUDE.md` and `copilot-instructions.md`) so that both agents were updating this file by themselves after every commit in each session. Then the file was periodically uploaded to a centralized location (my VPS or GitHub).

Even in this way however, you can understand that this was just giving me the ability to locate my sessions when actually using a specific machine, not access them from every machine. (Or at least SSHing to one of my machines, and knowing which session to resume there.) Plus it wasn’t scaling well, as projects, issues and sessions kept increasing.

## 2. Funes
The second solution came in the form of a utility called [Funes](https://github.com/huggingface/funes). This works by publishing memory to a Hugging Face dataset repo, and giving your agent some extra tools, like `recall`, `get` and other read functions. It’s very effective actually, as it’s able to recollect information from another session (even from a different machine) and bring it to your current session. The problem is that it’s a bit slow (it needs at least three tool uses to recall a session), and also it only works with Claude Code out of the box. Despite these disadvantages, I’m still using it.

## 3. My own solution
What’s the point of all those LLMs if you are not developing your own solution, right? Here’s what I did:
- I created a bash script that syncs both Claude Code sessions (`~/.claude/projects/`) and Copilot sessions (`~/.copilot/session-state/`) to my VPS, using `rsync`.
- This script was deployed as a job on every machine (on Windows machines via WSL) which runs every hour
- Then I created a web app running on my VPS which shows all my sessions in a page, with search and filtering capabilities. (This web app was based on FreeHand’s built-in web server.) The page is online so I can access it from anywhere.
- Each session is clickable and gives the user a script which can be used to easily connect to that machine (using SSH) and resume that session
- If the SSH connection is impossible, the user can at least see all the contents of the session, and/or summarize it using local AI. In this way, the user can start a new session on the current machine and paste the summary there.

## 4. Claude Code Cloud and/or Remote Control
Claude Code provides two native solutions:
- Cloud Sessions run directly on the cloud. You provide access to your GitHub account (that’s the drawback) and then you can start a cloud session based on one of your repos. Naturally, this session can be resumed from anywhere. I haven’t used this yet.
- Remote Control works somewhat differently. You start a normal session from a machine, and then you specify that you want this session to be remote-controlled. This gives you a link that you can open from any browser (or from Claude’s desktop app) and you can continue your session like that. The disadvantage is that your original session must stay open, which means that this specific machine must also stay turned on and online. Also, you can’t start new similar sessions, unless you have access to one of your machines.

## 5. Pi Roam
This is the latest solution and it’s trending heavily these days. So naturally I had to try it (FOMO is strong with this one). So what is this Pi Roam thing?
- It’s basically a server that you run on one of your machines.
- You then create a free Radius account and you get a Radius URL for that server
- You also connect your model provider to your Radius account (this can be considered a drawback)
- After that, you can use any browser to start sessions on the machine that the server is running. And obviously, you can go back to these sessions at any time, provided that this machine is online.
- However, it goes one step further: in the Radius web page, you can run some of the apps (that you are developing during that session) directly on the page, inside a provided iframe widget
- Additionally, you can invite other people to that session with a sharing link. These people are able to interact with your app in the widget, and they can even use the agentic session to give prompts and make real-time changes to the app

These ideas hold a lot of potential, but up to now I haven’t used the extra features. I just use the remote-session capabilities. I will have more to say for this platform in a future post.

## Conclusion
So there you have it. Ideas that you can use right now to take your agentic sessions with you anywhere you go (even during your Christmas holidays). Let me know if you find any of the above useful.
