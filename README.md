# EA Sports FC 25 — Community Sentiment & Engagement Analysis

**Live dashboard:** [Tableau Public](https://public.tableau.com/app/profile/mohammad.nazim.rehman/viz/EASportsFC25-CommunitySentimentEngagementAnalysis/Dashboard1)

## What this is

I pulled ~1,000 Steam reviews for EA Sports FC 25 and analyzed player sentiment over time — what's changing, what people are actually complaining about, and whether there's a pattern worth flagging to a community/product team. Built this to practice the kind of analysis I'd want to be doing in a role focused on community and fan experience: turning raw feedback into something a stakeholder could actually act on.

## Data

Reviews came from Steam's public API (`store.steampowered.com/appreviews/{app_id}`, app ID `2669320` for FC 25) — no login or API key needed, it's a public endpoint. Pulled recent English-language reviews with pagination, kept the review text, Steam's own thumbs up/down rating, helpful votes, playtime, and timestamp for each one.

## How I did it

Cleaned out empty/very short reviews and filtered out obvious non-English text (imperfect — a rough character-based check, so a few Romanian/Indonesian reviews slipped through since they use the same alphabet). Ran everything through VADER for sentiment scoring, which gives a score from -1 to +1 based on a pre-built word lexicon — didn't build or train a model, just used an existing tool.

Wanted to know how good that scoring actually was, so I checked it against Steam's own thumbs up/down for each review. They agreed 59.6% of the time. Not amazing, but that's expected — VADER can't catch sarcasm or slang ("this game is fire" reads as neutral/negative to it, even though it's clearly positive). Rather than trust the score blindly, I went and read the highest-upvoted negative reviews myself and hand-tagged what they were actually about.

First pass at daily sentiment was too noisy (1-4 reviews on a lot of days), so I rolled it up to weekly instead.

For themes, I read through the 30 most-upvoted negative reviews, noted the recurring complaints, and built a keyword-based tagger from what I found. Ran it, checked a random sample of what it missed ("Other" bucket), found a few gaps (slang, "runs like s***" type phrasing, references to hacking/accounts), and went back and refined the keyword list.

## What I found

Sentiment stayed pretty steady through most of the window — bounces between roughly 0.1 and 0.5 from late February to late July — then drops hard in the last week, down to around -0.4. That's a real break from the pattern, not just noise.

Also noticed review volume had already been sliding before that — from about 30 reviews/week in mid-May down to around 10/week by early August. So engagement was dropping before sentiment actually cratered.

The two complaints that show up almost every single week: performance/optimization (stuttering, crashes, frame drops) and monetization ("cash grab," Ultimate Team complaints). Those are the steady, ongoing issues. A newer theme — people mentioning the FC 27 announcement and feeling like FC 25 is already abandoned — only shows up in the last two weeks. It's real, but it's a smaller slice, not the main driver.

Worth saying plainly: the biggest single tagged category was just generic negativity with no specific complaint attached ("this game sucks," "trash," etc.). That's not a gap in my tagging — it's an actual finding. A lot of frustration doesn't come with a reason attached.

One honest caveat — that last week only has 8 reviews behind it vs. 15-30 in earlier weeks, so I'm treating it as an early signal, not a confirmed trend.

## If I were handing this to a team

Fix the ongoing stuff first — performance and monetization complaints aren't new, they're the steady baseline. Separately, get ahead of the "here we go again" reaction that shows up every time a new game gets announced, since that's probably going to repeat every year around launch season.

## Tools

Python (pandas, requests) for pulling and cleaning data, VADER for sentiment scoring, Tableau Public for the dashboard. Built in Google Colab.

## What's in here

- `notebook/` — the full pipeline: pulling data, cleaning, scoring, theme tagging
- `data/` — exported CSVs (weekly sentiment trend, weekly theme breakdown, full tagged dataset)
- Dashboard itself lives on Tableau Public (link at top), not a file in this repo

## Limitations

VADER doesn't handle sarcasm or gaming slang well. The last data point is a small sample and shouldn't be read as a confirmed trend yet. Theme tagging is keyword-based, not a trained model — I validated and adjusted it by hand, but it's not perfect, and some reviews are probably filed under the wrong theme.
