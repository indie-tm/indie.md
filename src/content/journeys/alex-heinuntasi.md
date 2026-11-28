---
title: "HeiNuntași: The Wedding App I First Built for My Own Wedding"
subtitle: "How an Android app that texted guests their table numbers in 2017 came back in 2024 as a web platform, and why the hard part now is reaching the couples"
person: "alex-gavruta"
date: 2026-11-27
lessons:
  - "Rebuild the feature people actually used"
  - "Give every family its own link"
  - "Pick the cheapest model that passes your test"
  - "Give away the invitation, sell the texts"
  - "A seasonal product needs to be visible before the season"
---

I have built mobile apps for more than ten years. Around 2015 and 2016, Alina and I were planning our wedding for 2017, and I did what a developer does with a problem like that: I built an app for it.

The first version was an Android app. It kept track of the guests, the seat at each table, and the schedule of the day. We used it at our wedding, and friends used it at a few of theirs.

## The text message was the product

Those weddings taught me which part mattered. It was not the guest list or the seating chart. It was the SMS: a personal message to each guest with their table number, or the program of the day. Guests did not need an app. They needed the right text at the right moment.

:::advice{slug="rebuild-the-feature-people-actually-used" category="product" person="alex-gavruta" title="Rebuild the feature people actually used"}
The 2017 version of HeiNuntași tracked guests, tables, and the schedule, but at Alex's wedding and his friends' weddings the feature that mattered was a personal SMS with each guest's table number or the program of the day. When he rebuilt the product in 2024, scheduled messages became the core and the paid part. A first version used by real people tells you which feature carries the value, and it is often not the one you planned around. Before a rewrite, list what users actually touched, and build the new product around that.
:::

## Back on the web in 2024

In 2024 I picked the project up again and rebuilt it as [HeiNuntași](https://heinuntasi.com), a web platform that works on any phone. Guests open everything in the browser, with no account and no app.

![HeiNuntași homepage: Află cine vine la nuntă, fără să suni pe toată lumea, with a phone showing the setup step Unde sărbătoriți?](/screenshots/heinuntasi.webp)

A couple starts by answering eight questions: names, date, time, venue. That is enough for a digital invitation. The invitation shows the venue with a link to Waze or Google Maps and works as the RSVP form at the same time. There are free and premium templates, with colors and small animations, and some of the visuals were made with AI.

## One link per family

Every family gets its own link by SMS. The invitation greets them by name, and each person answers for themselves: coming, not coming, or not sure yet, with companions and children added where needed. The answers land in one dashboard. Because the link belongs to one family, I always know whose answer is whose.

That is the promise at the top of the homepage: find out who is coming to the wedding without calling everyone.

:::advice{slug="give-every-family-its-own-link" category="product" person="alex-gavruta" title="Give every family its own link"}
HeiNuntași sends each guest family a personal link by SMS. The invitation greets them by name, every person answers for themselves, and the answer arrives already matched to the right row on the couple's list. A generic RSVP form leaves the couple guessing who a reply came from and calling people to check. When your users collect answers from a known list of people, give each person a link that already knows who they are. You remove the matching work and the follow-up calls in one step.
:::

## Messages on a timeline

The messages are the heart of it, as they were in 2017. Each one can be set by tone and style and can use variables, like the guest's name or the date of the wedding. They sit on a timeline: the invitation months ahead, a reminder before the RSVP deadline only for the families who have not answered, the address the day before only for those who are coming, the table number at noon on the day, and a thank-you after.

Tags group the guests by role, such as the godparents, the colleagues, or the guests from another city, so a message can go to one group only. Seating is part of it too: tables with seat counts, families assigned to them, and a printable list for the entrance.

## The import that reads handwriting

Couples arrive with their guest list in every form you can imagine. An Excel file, a PDF, a Google Sheets link, pasted text, a photo of a page, a list written by hand. The import tool reads all of them, pulls out the names, phone numbers, and tables, and suggests who comes together.

I compared several AI models on this job. I did not pick the strongest one. I picked the one that was good enough and cheaper than the others.

:::advice{slug="pick-the-cheapest-model-that-passes-your-test" category="product" person="alex-gavruta" title="Pick the cheapest model that passes your test"}
HeiNuntași's import reads guest lists from spreadsheets, PDFs, photos, links, pasted text, and handwriting. Alex tested several AI models on that job and chose one that was good enough and cheaper than the rest, not the strongest. A free product that calls a model during signup pays for each call before it earns anything. Build a small test set from real inputs, messy handwriting included, run every candidate on it, and pick the cheapest model that passes. Run the test again when prices change.
:::

## Free invitation, paid messages

The invitation is free, and so is the seating plan. The paid part is the SMS. The packs start at 99 RON for 100 messages and go up to 800 messages for larger weddings, they never expire, and a new account gets three test messages without a card. One detail every couple learns: a text without diacritics fits 160 characters, and with them only 70, so a single ș can double the cost of a message.

The free invitation is the way in. Digital invitations are a crowded category, and plenty of them are free. Texts cost real money to send, so a couple understands why that part has a price.

:::advice{slug="give-away-the-invitation-sell-the-texts" category="business" person="alex-gavruta" title="Give away the invitation, sell the texts"}
On HeiNuntași the digital invitation, the RSVP, and the seating plan are free, and the couple pays only for SMS packs, from 99 RON for 100 messages. Digital invitations are a crowded category where free is common, so the invitation works as the way in. Each text has a real cost to send, which makes the price easy to understand, and the packs never expire. Make the commodity part free, and charge for the piece that has a visible cost to you and a visible benefit to the buyer.
:::

## No users yet

When I presented at [Indie TM #21](/events/indie-tm-21-timisoara-november-2026), HeiNuntași had no users yet. I was working on SEO and promotion. Weddings are seasonal, and I expect demand to rise at the start of the year, so I want the product ready before then. The blog has been publishing wedding guides since September.

On Instagram and YouTube, posts about how the platform works and how the invitations look did poorly. Posts about wedding traditions did better: a scene set 300 years ago, an invitation idea based on GTA 6. The posts about the wedding gift, how much money to give, did best, and I think the [gift calculator](https://heinuntasi.com/instrumente/calculator-dar-nunta/) on the site is the reason. Then I noticed that the link in my Instagram bio still pointed to the homepage, not to the calculator.

## What the room told me

The room spent most of its time on partners. Venues, wedding planners, and the vendors every couple hires anyway: dresses, music, food, drinks, photo, and video. HeiNuntași could give those vendors visibility in front of couples who are planning, and a planner could include it in a package. Someone suggested wedding fairs, where future brides and vendors are in the same room, as a place to promote the product and test it at the same time. The full feedback is in [the recap of the evening](/events/indie-tm-21-timisoara-november-2026).

I have also been thinking about the Balkans, where weddings are big, but I do not know enough yet about the demand or the competition there. WhatsApp integration and a full wedding planner are on the list. The room added other events that need the same tools, from children's parties to divorce parties.

## What comes next

I have just launched premium invitations, and I want to test paid campaigns. The SMS packs and commercial partnerships are the other ways to earn. The app worked at my own wedding in 2017. Now it has to find the couples who are planning theirs in 2027.
