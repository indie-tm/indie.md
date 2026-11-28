---
title: "MQGrader: Giving a Math Teacher Her Weekend Back"
subtitle: "How a developer with 25 years of experience, laid off in the autumn, turned his wife's stack of tests into an AI grader that tells the teacher when it is unsure"
person: "gabriel-miron"
date: 2026-11-27
lessons:
  - "Build for the problem you watch at home"
  - "Make the model flag its own doubts"
  - "Students should not need an account to hand in a paper"
  - "Sell the whole flow, not the grading step"
  - "Count the cost of one paper before you set a price"
  - "Design the privacy of children's data first"
---

I have written software for 25 years. In the autumn of 2026 I was laid off. For a few weeks I did what everyone does after that: I updated my CV, looked for jobs, and went to interviews. Then I started to look at other projects, and the one that mattered was already in my house.

## The stack of tests at home

My wife, Laura, teaches math. If you live with a teacher, you know the stack: a pile of tests, a pen, and evenings and weekends that go into grading them. Every test is the same exercises checked again and again for a whole class, with partial credit for every half-right step. She was spending a lot of her time on it. I build software, and after the layoff I had the time.

That is how [MQGrader](https://mqgrader.ro) started. The site says "MQGrader by Laura Miron". She is the teacher. I write the code.

![MQGrader homepage: Weekendul tău, fără teancul de lucrări, with the teacher's review screen and two phone screens](/screenshots/mqgrader.webp)

:::advice{slug="build-for-the-problem-you-watch-at-home" category="mindset" person="gabriel-miron" title="Build for the problem you watch at home"}
Gabi did not go looking for a market after his layoff. He looked at the stack of tests his wife, a math teacher, was grading, and built MQGrader for it. A problem you see every week comes with things a survey cannot give you: the real workflow, the exact moment it hurts, and a first user who will tell you the truth about your product. Before you scan the internet for ideas, look at the work the people closest to you complain about, then check how many others do the same work the same way.
:::

## Finding the room

[Mircea](/people/mircea) told me to join the Indie TM community. I read the online conversations first, and for a while it was hard to follow them without context. Many of the problems the more experienced members talked about were not my problems yet. Slowly the exchange started to make sense. [Indie TM #21](/events/indie-tm-21-timisoara-november-2026) was my second meetup and the first time I had the screen.

## A test day, step by step

The product follows the way a test day actually goes.

The day before, the teacher uploads the test and the barem, the marking scheme. If there is no barem, MQGrader generates one from the requirements of the test, and the teacher reviews it and adjusts it. Every printed page carries a QR code.

At the end of class, students scan the code, pick their name, and photograph their paper with a phone. They need no account, no app, and no email address. If they have no phones, the teacher uploads the papers later.

After class, the grading runs in the cloud. Every paper is scored step by step against the barem, with partial credit.

Then the teacher reviews, but not every paper. Only the answers the model is unsure of. When the review is done, the results go out. Each student gets a personal link with the grade, the points for each exercise, and an explanation, and parents can read the same feedback. The teacher gets a report on the class, with the mistakes and the partial credit.

Students never make accounts. The QR code on the page already says which test it is, so the student only has to say who they are.

## Five levels of confidence

The decision I care about most is that the model has to say when it does not know. Every graded answer carries one of five confidence levels. The uncertain ones are flagged and marked on the photo of the paper, next to the reason. The teacher accepts the score or picks another one.

The AI does not decide on its own. The grade is the teacher's. What MQGrader takes away is the time spent on the answers that were never in doubt, so the teacher's attention goes to the ones that need a human.

:::advice{slug="make-the-model-flag-its-own-doubts" category="product" person="gabriel-miron" title="Make the model flag its own doubts"}
MQGrader grades every answer with one of five confidence levels and sends only the uncertain ones back to the teacher, marked on the photo of the paper next to the reason. A teacher will not trust a grader that is wrong with a straight face, and checking every paper again saves nothing. A confidence signal turns the model into a first pass and the human into the reviewer of the hard cases. If your product puts AI in front of a professional, design the doubt into the output, and let the expert spend their time only where the model is unsure.
:::

## Math first, then the rest

I built it for math first, because that was the stack at home. Then we tried it on Romanian and on other subjects. The site now lists math, physics, chemistry, biology, science, Romanian, and English.

Two smaller things came out of the design. The app works on a phone, so a teacher can review answers during a break or a free hour instead of carrying papers home. And every paper stays digital, which makes it harder for anyone to change an answer after the paper goes back to the student.

## What the room asked

At Indie TM #21, MQGrader was in demo and pilot, with a few teachers using it. I had put monetization on hold, to validate the market first and to sort out the administrative side. My working estimate was about 50 RON per month per teacher, set to cover part of the cloud and API costs.

The room thought the number was too low. A teacher with hundreds of students and a test every few weeks could cost more than that. The advice was to calculate the cost of one graded paper and to price against the time a teacher saves. They also asked whether teachers would pay, and not only whether they liked the app. And they named a barrier that has nothing to do with code: many teachers are wary of digital tools, and of the word AI.

Then there were the international products that already grade tests. What MQGrader has is the whole path, in the way Romanian teachers work, from the barem to the feedback a parent reads.

:::advice{slug="sell-the-whole-flow-not-the-grading-step" category="business" person="gabriel-miron" title="Sell the whole flow, not the grading step"}
International products already grade tests with AI, and the room at Indie TM #21 asked Gabi what MQGrader has that they lack. His answer is the full path: the test and its barem go in, students photograph their papers without accounts, the teacher reviews only the doubtful answers, and every student and parent gets feedback on a link. A single AI step is easy to copy and easy to compare on price. A whole workflow, fitted to how one country's teachers work, is harder to replace. Describe your product as the job it finishes, not the model call in the middle.
:::

## Children's data comes first

The hardest question was about data. The papers belong to children, many of them under 16. The room saw two ways to handle it. Either every parent gives explicit consent, or the papers never carry a name and each student is known by an anonymous code. Schools will not use the product until that part is right, so it has to be part of the design and not a feature for later.

:::advice{slug="design-childrens-data-privacy-first" category="product" person="gabriel-miron" title="Design the privacy of children's data first"}
MQGrader processes test papers written by children, many of them under 16, and that was the hardest question Gabi heard at Indie TM #21. Consent from every parent has to be collected and kept for every child. Papers that carry an anonymous code instead of a name remove most of the risk before it starts. A school will ask how its students' data is handled before it asks about features. If your product touches the data of minors, decide what it never needs to know, and build that into the first version.
:::

## What comes next

The site says it plainly: MQGrader is still in development and has no paid plan. Accounts are given on request and start as a demo, with one full test graded for a whole class. Anyone can try one paper a day without an account.

The homework from the room is clear. Work out the cost per paper. Find a price that still holds for the busiest teacher. Run a pilot where teachers pay. And make student data safe enough that a school can say yes.
