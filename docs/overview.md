[← Back to README](../README.md)

# Overview and features

A Markdown-defined Claude Code agent that researches Reddit gaming communities and drafts posts, replies and outreach messages. Nothing is published without the user's explicit approval.

## Overview

This repo contains no application code. The agent is a set of Markdown files (mission, rules and six skill playbooks) that Claude Code reads and follows. It reads subreddits through a browser session the user has already logged into, via Playwright MCP. It records each community's rules and tone, then writes drafts. A post, comment or message is sent only after the user replies with the exact approval phrase `ONAY: GÖNDER` ("APPROVE: SEND").

Usage guide: [KULLANIM.md](../KULLANIM.md)

## Features

- Maps the subreddits relevant to a game and records each one's rules, post formats, banned content, self-promotion tolerance and tone
- Scans hot, top and rising threads for themes, jargon and sensitive topics, and links every trend to its source post
- Writes a separate draft for each subreddit; the same text is never posted to two subreddits
- Drafts outreach messages that state their purpose, say replying is voluntary and keep pressure low
- Rehearses a thread offline as a local HTML mock-up before anything goes live
- Saves only patterns confirmed by several data points to the agent's memory
