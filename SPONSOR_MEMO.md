# Sponsor Memo: JobsDoctor

**Recommendation: Pause**
December 14, 2026

## Summary

JobsDoctor is live, has been used by outside testers, and improved its evaluated quality score from 79% to 90% over the course of development. The concept is distinctive and has clear growth potential. Before investing further, however, two questions need answers: whether there is a sustainable business model, and whether the product is differentiated enough from general-purpose AI assistants to justify a dedicated product. I recommend pausing to resolve those questions rather than continuing on momentum.

## Rationale

1. **Differentiation.** The central challenge for most AI products is the question "why not just ask ChatGPT or Claude?" JobsDoctor offers a structured experience a general chatbot does not: a guided intake, a reflection that surfaces patterns the user hasn't articulated, and a prescription with ranked career avenues, target companies, roles, pay ranges and a ready-to-use pitch. That is proprietary value, but the question is one of degree. Harvey, in legal AI, is defensible because it embeds deep legal expertise into the product. To reach a comparable level, JobsDoctor would need experienced career professionals shaping its methodology and reviewing its recommendations.
2. **Retention.** A job seeker is likely to use JobsDoctor once. A single-use product is better suited to a website than an app, and it is difficult to build a business around. Continuing would require features that bring users back, such as application tracking, interview preparation, or updating the prescription as a search evolves.
3. **Unit economics.** A complete visit costs about $0.06 in model usage (Claude Sonnet 5.5, roughly eight calls per visit). That is inexpensive for a single user, but someone has to pay for it, and repeat use multiplies the cost. Possible ways to fund it include an app fee, a subscription, or advertising, each of which would need to be tested. Further down the line, partnerships with university career centers could present an additional source of revenue.
4. **Conversation engineering.** The most difficult part of the build was shaping the conversation itself: getting the intake to ask the right questions, in the right order, at the right depth. Several attempts to redesign the intake made the output worse and were rolled back. Of all the areas of AI development, conversation design is among the least straightforward, and it is an open question how much depends on the model versus the design. A structured comparison of models and conversation designs would be a priority before scaling.
5. **Commitment required.** Bringing a product like this to market requires a full, sustained commitment. Given current time constraints, a deliberate pause is a better decision than a partial effort.

## Conditions to continue

- **Market analysis** of existing career apps to identify an underserved entry point.
- **Domain expertise:** at least one experienced career coach or recruiter to inform the intake and validate the output.
- **A retention feature** that demonstrates repeat use.
- **A pricing test** showing willingness to pay at or above the cost per visit.
- **A model and conversation-design comparison** using the existing 10-case evaluation set.

## Current status

- Live at [jobsdoctor.onrender.com](https://jobsdoctor.onrender.com)
- Evaluation score improved from 63 to 72 out of 80; feedback from outside testers drove several fixes
- Near-zero cost while paused: hosting and analytics run on free tiers, and model costs are incurred only on use

The potential is real, and perhaps everyone could use a Jobs Doctor. The pause is to make sure the business case is as strong as the concept before committing to it fully.
