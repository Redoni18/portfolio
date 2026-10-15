---
title: Highreel
description: Spotify Wrapped for any small business. Upload a spreadsheet of customer stats, and every customer gets their own animated year in review to tap through and share.
year: "2026"
period: "2026 — Present"
kind: personal
stack: [Nuxt 4, Cloudflare Workers, D1, R2, Better Auth, Whop]
links:
  live: https://highreel.app
featured: true
order: 4
preview:
  src: /projects/highreel/preview.webp
  alt: "Highreel: 'Give your customers their highlight reel.' surrounded by recap stickers such as '212 days in the app' and 'Top 6% of all readers', and two messages from a business"
  og: /projects/highreel/og.png
---

Every December, Spotify Wrapped takes over everyone's feed. People don't share it because they love Spotify. They share it because it's about *them*: their numbers, their year. Plenty of companies would like to give their own customers something like that, but building one takes engineering time that a gym, a newsletter or a small online shop doesn't have.

Highreel is that, for any small business. The business fills in a spreadsheet with one row per customer and that customer's numbers for the year: days they showed up, orders they placed, issues they opened, their longest streak. It uploads the sheet, and every row becomes that customer's Highreel, a few full-screen story slides with their own numbers, animated, ending in a card they can save and post. The business sends the links from its own email account or on WhatsApp, and each Highreel that gets shared carries a small "Made with Highreel" link back.

So someone who uses a habit-tracking app opens a link on their phone and taps through: 212 active days, a 41-day streak, 1,180 habits checked off, their favorite routine, the top 5% of all users, a note from the founder, and a card to share.

::gallery{cols="4"}
:figure{src="/projects/highreel/slide-calendar.webp" alt="A Highreel slide on deep indigo: 'You showed up on 212 days.' above a year of tiny calendar squares, most of them lit" caption="A year, day by day" width="720" height="1280"}
:figure{src="/projects/highreel/slide-streak.webp" alt="A Highreel slide on pale pink: 'You read 22 weeks in a row.' with a red chain of links lit up across the top" caption="A streak as a chain" width="720" height="1280"}
:figure{src="/projects/highreel/slide-rank.webp" alt="A Highreel slide in the Paper design: 'You're one of our top 9% customers.' above a grid of a hundred dots with the top ones filled in green and one marked 'You're here'" caption="The Paper design" width="720" height="1280"}
:figure{src="/projects/highreel/slide-photo.webp" alt="A Highreel slide on yellow with a polaroid of an illustrated campfire under a night sky, captioned 'Last night around the fire'" caption="A group photo" width="720" height="1280"}
::

## How it's built

It's a single Nuxt 4 app, and the whole thing runs as **one Cloudflare Worker**: the marketing pages, the business's workspace, the public Highreel pages and the API. Data lives in D1, Cloudflare's SQLite database. Logos and photos live in R2, its file storage. Sign-in is Better Auth, running inside the same Worker, and the cleanup jobs the privacy policy promises run on Cron Triggers.

The business side is a dense, spreadsheet-style editor. There's a grid that shows as many rows as fit on the screen, with cells you edit in place and errors flagged in red, next to a live phone preview of whichever customer is selected. A design editor sits beside it for the wording, the look and the order of the slides. The customer side is the opposite: one small, fast page that has to look good on a phone on mobile data.

## What the write-ups cover

Most of the work that turned out to be interesting came from the platform. A Worker has a fixed memory limit, D1 has no row-level security, and a public page that people open from a chat message has to load fast. Each of those shaped a part of the codebase.

::link-card{title="Keeping businesses apart without row-level security" description="Why Highreel runs on Cloudflare, and how one data layer, two kinds of tests and a 404 keep every business inside its own data." to="/projects/highreel/architecture"}
::

::link-card{title="50,000 rows in 128 MB" description="Measuring a Worker's memory first, paging every route, and the one-character fix that took a query from 80 seconds to 0.04." to="/projects/highreel/big-sheets"}
::

::link-card{title="Animations that are also images" description="Story slides in plain CSS, where every element's resting style is its final frame, so reduced motion and saved images come for free." to="/projects/highreel/scenes"}
::
