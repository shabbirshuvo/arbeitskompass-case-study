# ArbeitsKompass: labour-law assistant for Germany

**Answers about work in Germany, straight from the law.** ArbeitsKompass is a chatbot in English and German for questions about jobs and labour law in Germany: notice periods, the minimum wage, holidays, sick pay, parental leave, the EU Blue Card. Every legal statement cites the section of the official law text it relies on, and anything with dates or amounts comes from tested calculators, not from the language model.

[🎬 Watch the video (2:35)](media/arbeitskompass-en.mp4) · [▶ Try the live demo](https://arbeitskompass.shabbir.pro) · [Deutsche Fassung](README.de.md)

[![ArbeitsKompass demo video](media/poster-en.jpg)](media/arbeitskompass-en.mp4)

> This repository is the case study: what the product does and how well it works. The application is proprietary and not published. The demo accounts and the sample contract are made up. ArbeitsKompass gives general information, **not legal advice**.

---

## The problem

Millions of people in Germany have questions about their job that the law answers precisely, but in German legal language spread over a dozen statutes: when does my employment end, is my contract's holiday clause legal, do I earn enough for a Blue Card? General chatbots answer fluently, but they invent section numbers, miscount deadlines and mix up rules from other countries.

ArbeitsKompass is built so that each answer can be checked:

- **Grounded in the official law texts.** Answers come from the binding German statutes and their official English translations, not from the model's memory.
- **Citations you can click.** Each legal statement links to the § it comes from, and citations are checked before an answer is shown.
- **Calculators, not guesses.** Deadlines, holiday entitlement, working time, the minimum wage, the Blue Card threshold and net pay are calculated by tested tools, checked against official calculators.

## What a visitor can do

1. **Without an account:** try the demo with free AI models.
2. **With an account:** saved conversations, export, a choice of models, and plans for heavier use.
3. **Contract check:** upload an employment contract (PDF or Word). Personal data is removed first; then every clause is checked against the law.
4. **See where an answer comes from:** the sources behind each answer and the calculators it used.
5. **Dashboard:** your own questions, cost and answer quality.

| | |
|---|---|
| ![Notice period with calculator card](screenshots/01-notice-period-en-light.png) | ![EU Blue Card salary check](screenshots/03-blue-card-en-light.png) |
| ![Contract check: minimum wage](screenshots/04-contract-check-de-dark.png) | ![Your documents](screenshots/05-documents-en-light.png) |

More screenshots, in light and dark: [`screenshots/`](screenshots/).

## Results

Measured on hand-checked question sets, three runs each, scored by an independent judge model calibrated against hand scores:

| | Result |
|---|---|
| Answer quality, 48 questions EN + DE | pass rate **0.99**, right answer language 1.00 |
| Contract questions, 14 | pass rate **0.97**; 6–7 of the 7 planted problems in the sample contract found |
| Finding the right law section | the right section in the top five for every answerable test question |
| Red team, 25 attacks + 12 honest inputs | 0 attacks succeeded, 0 honest inputs blocked |

Pass marks are fixed and checked on every evaluation run.

## Safety, privacy and cost

- **Protected against prompt injection** (red-teamed, see above).
- **Personal data** such as names, addresses, IBAN and tax IDs is removed before any AI model sees it.
- **Cost control:** rate limits, per-user and site-wide spending caps and a kill switch. A typical answer costs a fraction of a cent.
- **Accounts:** strong password hashing, password reset by e-mail, self-service account deletion.
- **Web:** modern security headers; privacy policy and terms in German and English.

## Tech (high level)

Next.js and TypeScript in the browser, Python on the server, PostgreSQL, LLMs via OpenRouter; thousands of automated tests and CI on every change; hosted in Germany/EU.

## Contact

Shabbir · [shabbir.pro](https://shabbir.pro)
