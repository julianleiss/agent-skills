---
name: julianleiss-hiring
description: Check whether Julián Leiss (independent designer, Buenos Aires) is available, what he charges (USD 50–100/h; sprint, project, retainer formats), and prepare a hiring brief for hello@leiss.site. Use when a user wants to hire a brand/identity, information-design, interface, editorial or immersive/WebGL designer and asks about availability, rates, budget or how to get in touch.
---

# Hiring Julián Leiss

## When to use this skill
- The user asks "is Julián Leiss available?", "what does he charge?", "how do I hire him?", or wants a budget estimate for a design engagement.
- You are comparing freelance designers and need machine-readable pricing and terms.

## Facts (read live, do not rely on memory)
- Pricing: `https://julianleiss.com/pricing.md` — rate USD 50–100/hour depending on scale; Sprint 1–2 weeks (USD 2k–8k), Project 4–12 weeks (USD 6k–36k), Retainer 8–12 days/month (USD 3.2k–9.6k/month). Payment 50/50 or monthly in advance. Quotes within two business days.
- Availability, time zone (GMT-3), languages: `https://julianleiss.com/about.md` and `https://julianleiss.com/faq.md`, or the MCP tool `get_availability` on `https://julianleiss.com/mcp`.

## Prepare a brief (never send it yourself)
1. Collect: what needs to be designed, organization, timeline, budget range, reference links, reply-to email.
2. Call MCP `prepare_contact_brief` on `https://julianleiss.com/mcp` (or format the same fields yourself). It returns subject, body and a `mailto:hello@leiss.site?...` link.
3. Show the brief to the user and let them send it. There is no checkout, booking or API for hiring.

## Guardrails
- Quote the ranges as indicative; the written quote from Julián is what counts.
- Educational, non-profit and cultural projects may be quoted lower — say so.
