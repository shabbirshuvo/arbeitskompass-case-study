# What we learned building it

Short notes on what shaped ArbeitsKompass. The product is proprietary; these notes describe outcomes, not internals.

**Measure, don't assume.** Several more sophisticated search techniques were built and compared on the same labelled test set. The simpler setup won and became the default. Every component has to beat the baseline to stay.

**Code calculates, the model explains.** Anything with a date or an amount comes from a tested calculator; rates and thresholds have one home with their source and date, so the yearly update is one change.

**English and German are both first class.** UI, answers and search work in both languages; English speakers get answers based on the binding German texts.

**A perfect score can still miss the point.** Tests said the right section was found, yet the deciding sentence was not in front of the model. Rule: check that the answer's evidence is complete, not only that the right § was found.

**Test the question a real user types first.** One-topic contract questions scored well, but "check my whole contract" missed almost everything until it was fixed (0 → 6–7 of 7 planted problems). Rule: walk every feature with real models before calling it done.

**Read the passing answers too.** A judge model passed an answer with a made-up date. Rule: read a sample of passing answers, not only the failures.

**Don't promise a legal category from a job title.** Unclear cases now say "not determined" and name who decides.

**Test the trivial inputs live.** A plain "Hi there" once triggered a full legal search on the live site. Greetings now get a simple reply.
