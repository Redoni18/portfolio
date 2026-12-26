---
title: Highreel
description: A personal year in review for every customer. A business uploads a spreadsheet, and each person on it gets their own animated story to tap through and share.
year: "2026"
period: "2026 — Present"
kind: personal
stack: [Nuxt 4, Cloudflare Workers, D1, R2, Cloudflare Queues, Amazon SES, Better Auth, Whop]
links:
  live: https://highreel.app
featured: true
order: 4
preview:
  src: /projects/highreel/preview.webp
  alt: "Highreel: 'Give your customers their highlight reel.' surrounded by recap stickers such as '212 days in the app' and 'Top 6% of all readers', and two messages from a business"
  og: /projects/highreel/og.png
---

Every December, the big apps give people a story of their year, and those stories take over everyone's feed. People don't share them because they love the app. They share them because they're about *them*: their numbers, their year. Plenty of smaller companies would like to give their customers something like that, but building one takes engineering time that a gym, a newsletter or an online shop doesn't have.

Highreel does it from a spreadsheet. The business fills in one row per customer with that customer's numbers for the year: days they showed up, orders they placed, issues they opened, their longest streak. Every row becomes that customer's Highreel, a few full-screen story slides with their own numbers, animated, ending in a card they can save and post. The business picks one of fourteen designs, rewrites any line it wants, and can add its own photos, fonts and a song.

Then it sends them the way it already reaches people: by email from its own domain, through its newsletter tool, on WhatsApp, or with one link and a QR code for everyone. A business with its own app or members' area can show each person their Highreel right there. Every Highreel that gets shared carries a small "Made with Highreel" link back.

So someone who uses a habit-tracking app opens a link on their phone and taps through: 212 active days, a 41-day streak, 1,180 habits checked off, their favorite routine, the top 5% of all users, a note from the founder, and a card to share.

The first customers to get one were my own. I wanted this for the people who make gifts on [Forevermore](/projects/forevermore), and in December 2026 they got their year by email. Members with an account also find it on their Forevermore home page.

::gallery{cols="4"}
:figure{src="/projects/highreel/slide-calendar.webp" alt="A Highreel slide on deep indigo: 'You showed up on 212 days.' above a year of tiny calendar squares, most of them lit" caption="A year, day by day" width="720" height="1280"}
:figure{src="/projects/highreel/slide-streak.webp" alt="A Highreel slide on pale pink: 'You read 22 weeks in a row.' with a red chain of links lit up across the top" caption="A streak as a chain" width="720" height="1280"}
:figure{src="/projects/highreel/slide-rank.webp" alt="A Highreel slide in the Paper design: 'You're one of our top 9% customers.' above a grid of a hundred dots with the top ones filled in green and one marked 'You're here'" caption="The Paper design" width="720" height="1280"}
:figure{src="/projects/highreel/slide-photo.webp" alt="A Highreel slide on yellow with a polaroid of an illustrated campfire under a night sky, captioned 'Last night around the fire'" caption="A group photo" width="720" height="1280"}
::

## How it's built

It's a single Nuxt 4 app, and the whole thing runs as **one Cloudflare Worker**: the marketing pages, the business's workspace, the public Highreel pages and the API. Data lives in D1, Cloudflare's SQLite database. Logos and photos live in R2, its file storage. Sign-in is Better Auth, running inside the same Worker. Emails to customers go through a queue, then out through Amazon SES or the business's own mailbox, and the scheduled jobs run on Cron Triggers.

The business side is a dense, spreadsheet-style editor. There's a grid that shows as many rows as fit on the screen, with errors flagged in red, next to a live phone preview of whichever customer is selected. You can select, copy and paste cells to and from Excel or Google Sheets. A design editor sits beside it for the wording, the look and the order of the slides. The customer side is the opposite: one small, fast page that has to look good on a phone on mobile data.

## What the write-ups cover

The first three are about the platform. D1 has no row-level security, a Worker has a fixed memory limit, and a public page that people open from a chat message has to load fast. The last two are about fitting into what a business already has: the ways it reaches its customers, and its own website or app.

::link-card{title="Keeping businesses apart without row-level security" description="Why Highreel runs on Cloudflare, and how one data layer, two kinds of tests and a 404 keep every business inside its own data." to="/projects/highreel/architecture"}
::

::link-card{title="50,000 rows in 128 MB" description="Measuring a Worker's memory first, paging every route, and the one-character fix that took a query from 80 seconds to 0.04." to="/projects/highreel/big-sheets"}
::

::link-card{title="Animations that are also images" description="Story slides in plain CSS, where every element's resting style is its final frame, so reduced motion and saved images come for free." to="/projects/highreel/scenes"}
::

::link-card{title="Five ways to send the same link" description="From the business's own domain, its newsletter tool, its mailbox, one public link with a QR code, or WhatsApp." to="/projects/highreel/deliverability"}
::

::link-card{title="Fitting into the platform a business already has" description="A banner or a player in two lines of HTML, guides for Shopify and WordPress, and a small API for a business's own app." to="/projects/highreel/api"}
::
