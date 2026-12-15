# ArbeitsKompass: answers about work in Germany, from the law itself

**Questions about work in Germany, answered from the law itself.** ArbeitsKompass replies in English or German, quotes the official law texts and links to them. You can upload your own employment contract and ask what it means for you, or use quick helpers for everyday questions such as notice periods.

[▶ Watch the video (1:59)](https://youtu.be/n7YC7Wmw5I8) · [Try the live demo](https://arbeitskompass.shabbir.pro/en) · [Deutsche Fassung](README.de.md)

[![ArbeitsKompass demo video](media/poster-en.jpg)](https://youtu.be/n7YC7Wmw5I8)

> Demo accounts and the sample contract are made up. ArbeitsKompass gives general information only, **not legal advice**. Code walkthrough available in interviews.

---

## The problem

Many people in Germany have questions about their job that the law answers precisely, but in German legal language spread over a dozen laws: When does my job end? Is the holiday clause in my contract legal? Do I earn enough for an EU Blue Card? General chatbots answer fluently, but they make up section numbers, miscount deadlines and mix in rules from other countries.

ArbeitsKompass is built so that every answer can be checked:

- **From the official law texts.** Answers rely on the German laws and their official English translations.
- **Sources you can click.** Each legal statement links to the section it comes from.
- **Dates and amounts are calculated, not guessed.** Notice periods, holiday entitlement, working time, the minimum wage, the Blue Card salary threshold and net pay come from tested calculators, compared with official ones.

## What you can do

1. **Ask a question.** "When does my job end?" gets the last working day, the notice period and § 622 BGB, with a link to the law text.
2. **Upload your own contract** (PDF or Word). Names, addresses, IBAN and tax ID are removed before it is read.
3. **Check the whole contract.** Every clause is compared with the law, for example pay of €8.77 an hour, below the legal minimum of €13.90.
4. **Try it without an account**, or sign up for free. The Plus and Pro plans show a complete payment flow in test mode, with no real money.
5. **Use it on a phone**, in light and dark mode, in English or German.

| | |
|---|---|
| ![Notice-period answer with the last working day and § 622 BGB](screenshots/01-notice-period-en-light.png) | ![Contract check: pay below the minimum wage](screenshots/04-contract-check-de-light.png) |
| ![Your uploaded documents](screenshots/05-documents-en-light.png) | ![Plans, with payments in test mode](screenshots/06-plans-test-mode-en-light.png) |

More screenshots, in light and dark: [`screenshots/`](screenshots/).

## The operator stays in control

An app that answers legal questions for strangers needs an owner who can step in:

- New accounts, payments and own keys wait for approval.
- Daily and monthly spending limits for the whole site.
- One switch turns the chat off.

<img src="screenshots/07-operator-controls-phone-en.png" alt="Operator controls on a phone: chat switch, spending limits, approvals" width="300">

## How well it works

Checked against question sets with known correct answers, in English and German:

| | Result |
|---|---|
| Everyday labour-law questions, 48 | **99 %** answered correctly, always in the language of the question |
| Questions about an uploaded contract, 14 | **97 %** answered correctly; 6–7 of the 7 problems hidden in the sample contract found |
| Finding the right section of the law | right section found for every answerable test question |
| 25 attempts to misuse the chat | none succeeded, and no honest question was blocked |

## Privacy and safety

- Personal data in uploaded documents is removed before the document is read.
- Users can export their conversations and delete their account themselves.
- Privacy policy and terms in German and English.

## Tech

Next.js, TypeScript, FastAPI, PostgreSQL; hosted in the EU.

## Contact

Shabbir Ahmed Shuvo · [shabbir.pro](https://shabbir.pro)
