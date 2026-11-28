---
title: "Indie TM #21: A Stack of Tests and a List of Wedding Guests"
subtitle: "What we learned at our twenty-first meetup, the first with a sponsor, where Gabi showed MQGrader, an AI grader that started with his wife's math tests, and Alex showed HeiNuntași, the wedding app he first built for his own wedding"
date: 2026-11-27
location: "DevPlant Cowork, Timisoara"
link: "https://luma.com/za6tmsj8"
image: "/images/events/indie-tm-21.webp"
presenters:
  - gabriel-miron
  - alex-gavruta
  - mircea
---

Two weeks after [Indie TM #20](/events/indie-tm-20-timisoara-november-2026), where the community rules went up on a slide, we were back under the wooden beams at DevPlant. Twenty-six people came. The night had two presentations instead of a show and roast: [Gabi](/people/gabriel-miron) in the first half, [Alex](/people/alex-gavruta) in the second.

Both had built something for a problem at home. Gabi's wife grades math tests. Alex wrote his app for his own wedding. Neither had a paying customer yet. So the room spent most of the evening on the second rule: building is easy, selling is hard.

## A first sponsor, and the format

This was the first Indie TM with a sponsor. [SingleFax](https://singlefax.com), the no-signup fax service that [Mircea](/people/mircea) runs, paid for the water and the snacks.

[Raul](/people/raul) opened with the format, for the newcomers. A presentation is one member's story, with the room's feedback at the end. A show and roast is a few minutes for each project and a few minutes of reactions. The conversation continues in the community WhatsApp group, which has passed a hundred members. He also repeated the third rule: show your workflow, not just your product, because someone else's process is the part you can learn from.

There was also a short pitch for a program aimed at builders of AI products and automations. It gives credits for AI models and services, and it lets you add a margin on top of the usage costs your customers run up. An event about making money from AI solutions was announced for later.

## Mircea's tools: a directory that lists itself, and an inbox for agents

Mircea showed what he has been building next to SingleFax. [MicroSaaS Directory](https://microsaas.directory) is on its second version. Submissions can be automated through [MCP](https://modelcontextprotocol.io/): the directory analyzes the site and lists the product on its own, with site and security checks, reports, and some gamification on top. Raul added that members can list their products on the community's own site too, for the visibility.

The second tool came out of his own workload. Mircea runs several products with AI agents, and the support mail coming in across many agents and products had become hard to follow. So he built an email tool for AI agents. It works today, and there is a waitlist.

:::advice{slug="sell-the-tool-your-own-setup-needed" category="product" person="mircea" title="Sell the tool your own setup needed"}
Mircea runs several products with AI agents doing part of the work, and the support mail arriving across many agents and products became hard to follow. He built an email tool for agents to fix it, then opened a waitlist. Builders who automate their own business keep running into gaps nobody has filled yet, because the setup itself is new. When you build a fix for your own workflow, you already have one real user and a demo. Ask whether the people who run the same setup would pay for it, and put up the waitlist before you polish anything.
:::

## Gabi and the stack of tests

![Gabi presenting MQGrader at Indie TM #21, next to a screen showing the homepage headline Weekendul tău, fără teancul de lucrări](/images/events/indie-tm-21-gabi.webp)

Gabi is a software developer with 25 years of experience. He joined the community about two months earlier, after he was laid off, because Mircea told him to come. He read the online conversations first and had been to one meetup before this one. At first, he said, it was hard to follow the talk without context, and many of the problems the more experienced members discussed were not his problems yet.

After the layoff he spent a few weeks on the CV, the job search, and the interviews. Then he started to look at other projects, and the closest one was at home. His wife teaches math and spends a lot of her time grading tests.

[MQGrader](https://mqgrader.ro) is the result. The teacher uploads the test. The app generates the barem, the marking scheme, from the requirements of the test. Students, or the teacher, scan the papers through a QR code. The grading runs in the cloud, and every student gets the results on a personal link.

The design choice that stood out was how the app admits doubt. It grades with five confidence levels and flags the exercises where it is unsure, so the teacher checks the risky answers instead of all of them. The teacher gets a report on the mistakes and the partial credit. Students and parents read the feedback without the students creating accounts. It started with math and has been tried on Romanian and other subjects. It works on a phone, so a teacher can review during a break. And a digital copy of every paper makes it harder to change an answer after the paper goes back to the student.

The story from the layoff to the first teachers is in [Gabi's MQGrader journey](/journeys/gabriel-mqgrader).

### 50 RON a month, and the teacher with hundreds of students

MQGrader was in a demo and pilot phase, with a few teachers testing it. Money was on hold while Gabi validates the market and sorts out the administrative side. His working estimate was about 50 RON per month per teacher, set to cover part of the cloud and API costs.

The room thought that was too low. A teacher with hundreds of students and repeated tests can cost more in API calls than 50 RON. The suggestion was to work out the cost of one graded paper first, then price against the time the teacher saves and the resources each paper uses.

:::advice{slug="price-the-paper-not-the-teacher" category="business" person="gabriel-miron" title="Price the paper, not the teacher"}
Gabi's first estimate for MQGrader was about 50 RON per month per teacher, picked to cover part of the cloud and API bill. The room at Indie TM #21 pointed at the teacher with hundreds of students and repeated tests: on a flat price, the heaviest users cost the most and pay the same. When every unit of work calls a paid model, start from the cost of one unit, here one graded paper. Then price against what the customer saves, hours of grading, and check that your busiest customer still leaves you a margin.
:::

The other questions were about demand. International products already grade tests, and the room talked about where MQGrader stands apart: the whole flow, from uploading the test to the feedback that reaches the student and the parent. They also asked whether teachers would pay for it, and not only whether they were interested.

:::advice{slug="ask-the-pilot-users-to-pay" category="business" person="gabriel-miron" title="Ask the pilot users to pay"}
MQGrader had a few teachers trying it for free, and the advice from the room at Indie TM #21 was to test whether teachers will pay, not only whether they like it. Interest costs nothing to give. A teacher who says the app is useful has told you nothing about their budget. Before the free pilot turns into a habit, put a price in front of the same people, even a small one. The answer tells you whether you have a business or a favor.
:::

The room also named the biggest barrier, and it is not technical. Many teachers are wary of digital tools, and many are wary of the word AI.

:::advice{slug="lead-with-the-weekend-not-the-ai" category="distribution" person="gabriel-miron" title="Lead with the weekend, not the AI"}
At Indie TM #21 the room named teachers' distrust of digital tools, and of the word AI, as the biggest barrier for MQGrader. Its homepage already shows the way around it: the headline is "Weekendul tău, fără teancul de lucrări", your weekend without the stack of papers, and artificial intelligence only shows up in the second sentence. A buyer who is wary of the technology still wants the outcome. Put the hours they get back in the headline, say clearly that a person makes the final call, and let the model be a detail of how it works.
:::

### Children's data

The hardest question was about GDPR. The papers belong to minors, many of them under 16. Two ways came up: explicit consent from the parents, or papers with no names and nothing else that identifies a student, for example an anonymous code for each one. Either way, the room agreed that schools will not use the product until their students' data is compliant and secure.

:::advice{slug="replace-the-students-name-with-a-code" category="product" person="gabriel-miron" title="Replace the student's name with a code"}
MQGrader processes test papers written by children, many of them under 16, and that was the hardest question in the room at Indie TM #21. There were two routes: explicit consent from every parent, or papers that never carry a name, with each student known only by an anonymous code. Consent has to be collected and kept for every child. A code removes most of the risk from the start. If your product touches the data of minors, decide what it does not need to know before you decide what it does, because a school will ask about that before it asks about features.
:::

## Alex and the wedding that started it

![Alex presenting HeiNuntași at Indie TM #21, with the homepage headline Află cine vine la nuntă on the screen behind him](/images/events/indie-tm-21-alex.webp)

Alex has built mobile apps for more than ten years. He started this one around 2015 and 2016, for his own wedding in 2017. It kept track of the guests, the seats at each table, and the schedule of the day. The feature that earned its place was the SMS: a personal text to each guest with their table number or the program of the day. Friends used it for a few more weddings after his.

In 2024 he picked it up again and rebuilt it as a web platform that also works on a phone. [HeiNuntași](https://heinuntasi.com) has digital invitations, RSVP management, scheduled messages, and seating. An invitation links the venue to Waze or Google Maps and asks each family who is coming, with companions and children. The answers land in one dashboard. Every guest or family gets a personal link by SMS, so each answer arrives with a name on it.

Messages can be set by tone and style, use variables like the guest's name and the wedding date, and sit on a timeline. Tags group the guests by role. An import tool reads guest lists from links, spreadsheets, PDFs, images, plain text, and handwriting. Alex compared several AI models for the import and picked one that was good enough and cheaper than the rest.

There are free and premium templates, with colors and small animations, and some visuals were made with AI. The free invitation is the way in. The paid part is mostly the SMS, with packs that start at 99 RON for 100 messages. The rest of the story is in [Alex's HeiNuntași journey](/journeys/alex-heinuntasi).

### No users yet, and a season coming

HeiNuntași had no users yet. Digital invitations are a crowded category, and Alex was working on SEO and promotion. Weddings are seasonal: he expects demand to rise at the start of the year, and he wants the product ready before then.

:::advice{slug="publish-before-the-season-starts" category="seo" person="alex-gavruta" title="Publish before the season starts"}
Couples plan weddings on a calendar, and Alex expects demand for HeiNuntași to rise at the start of the year. Search pages need months to rank, so the pages that should catch January's searches have to be live in the autumn, and HeiNuntași's blog has been publishing wedding guides since September. If your market has a season, count backwards from it: content and SEO first, then the polish. Be visible on the day people start looking, not on the day you finish building.
:::

He posted on Instagram and YouTube about how the platform works and how the invitations look. Promoting the product directly did poorly. Content about wedding traditions did better, including a scene set 300 years ago and an invitation idea inspired by GTA 6. What drew the most attention was the gift: how much money to give at a wedding. HeiNuntași has a [wedding gift calculator](https://heinuntasi.com/instrumente/calculator-dar-nunta/), and Alex thinks that is why.

Then he spotted the leak himself. The link in his Instagram bio pointed to the homepage, not to the calculator. The room's advice was to measure the results of each kind of post more clearly, and to send people straight to the feature the post was about.

:::advice{slug="post-about-the-guests-question" category="distribution" person="alex-gavruta" title="Post about the guest's question, not your product"}
Alex's Instagram and YouTube posts about how HeiNuntași works drew little attention. The content about how much money to give at a wedding drew the most, likely because the site has a gift calculator behind it. Nobody follows an account to watch a product demo. Everyone invited to a wedding wonders what to put in the envelope. Find the question your audience already asks each other, build a small free tool that answers it, and let your posts point at the tool.
:::

:::advice{slug="send-the-click-to-the-tool" category="distribution" person="alex-gavruta" title="Send the click to the tool, not the homepage"}
When Alex's wedding gift content started to draw attention, the link in his Instagram bio still went to the HeiNuntași homepage. Someone who watched a video about gift amounts and taps the link wants the calculator, not a pitch for digital invitations, and the homepage makes them look for it. Point the link at the exact page the content promised, give each channel its own tracked link, and you will know which post brought which signup.
:::

### Vendors, planners, and the wedding fair

On money, Alex had just launched premium invitations and planned to test paid campaigns. The SMS and commercial partnerships are the other ways to earn. The room spent most of its time on the partnerships. Venues, wedding planners, and the vendors a couple hires anyway: dresses, music, food, drinks, photo, and video. HeiNuntași could give those vendors visibility in front of couples who are planning, and a planner could include it in their packages. Someone suggested wedding fairs, where future brides and vendors are in the same room, to promote the product and validate it at the same time.

:::advice{slug="reach-couples-through-their-vendors" category="distribution" person="alex-gavruta" title="Reach couples through the vendors they already hired"}
HeiNuntași has no users yet, in a crowded category, and the room at Indie TM #21 pointed Alex at the people a couple meets before they ever search for an invitation app: venues, wedding planners, photographers, musicians, caterers, and dress shops. Each of them works with many couples every season. A planner can put the app in a package, a venue can hand out the link, and in return the vendors get seen by the couples. Wedding fairs gather brides and vendors in one place, so test the pitch there first. When your buyer shows up for a few months and then disappears, borrow the reach of the people they hire.
:::

Alex is also thinking about the Balkans, where weddings are big, though he does not know enough yet about the demand or the competition there. WhatsApp integration and a full wedding planner are on the list. The room added other events that need the same tools, from children's parties to divorce parties. What a WhatsApp version would cost was not clear from the discussion.

## Twenty-one editions in

![The room at DevPlant Cowork during the second half of Indie TM #21, with the audience facing the screen under the wooden beams](/images/events/indie-tm-21-room.webp)

Two products, both built for a problem at home, and the same questions for both: who pays, how much, and how do they find you? Gabi has teachers who like the app and a price that may be too low. Alex has an app that worked at his own wedding and an audience that cares more about the gift than the invitation. Both went home with homework that is not code.

The next Indie TM is planned for around December 11. If you are building something, bring it. If you are not, you have thirty days.
