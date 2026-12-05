# Canada Citizenship Study: a free practice site for the citizenship test

![Study guide overview](docs/screenshot.png)

**Live site: [citizenship-test.n-sperantova.workers.dev](https://citizenship-test.n-sperantova.workers.dev)**

## The problem

New immigrants preparing for the Canadian citizenship test have to study a long official guide, *Discover Canada*. Many are studying in a second language, and the guide alone gives no way to check what you actually remember.

## What I built

A free, friendly study companion that follows a simple routine: **read, practise, remember**.

- **11 chapters** of clear reading notes based on *Discover Canada*, each linked to the official page.
- **A short quiz after every chapter**, with explanations for each answer.
- **195 extra practice questions** tagged by chapter.
- **A full-book test** that mixes questions from the whole guide.
- **Progress saved on the device:** it remembers chapters read, quizzes completed and where you stopped reading. There is no account and no data collection.

## Customer-experience decisions

As an immigrant to Canada myself, I built it for people in the same situation:

- **Plain language and a calm design** for learners who may be anxious or studying in English as a second language.
- **Honest positioning:** a clear banner says it is an unofficial tool, not affiliated with the Government of Canada, and points to the official guide as the primary source.
- **Private by design:** everything runs in the browser and nothing is sent to a server.
- **Works anywhere:** one static page, mobile-friendly, with no installation or sign-up.

## How AI helped

I designed the study flow and the learning experience, and built the app with an AI coding assistant. The practice questions were checked against the official guide for accuracy.

## Tech

HTML · CSS · JavaScript (no frameworks) · browser localStorage · Cloudflare Workers static hosting

## Run it

Open `index.html` in any modern browser.

## Source and attribution

Chapter content is adapted from *Discover Canada: The Rights and Responsibilities of Citizenship*, © His Majesty the King in Right of Canada, represented by Immigration, Refugees and Citizenship Canada. It is reproduced for non-commercial educational use and is not an official version. Read the official guide at [canada.ca](https://www.canada.ca/en/immigration-refugees-citizenship/corporate/publications-manuals/discover-canada.html).

## License

The code and original practice questions are MIT licensed, see [LICENSE](LICENSE). The *Discover Canada* content is not covered by this license.
