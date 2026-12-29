# AI / Tech / Cyber Briefs

## Live: https://manthanlabs.cv/Daily-Briefs

Bro, welcome.

This is my daily dose of "wait, WHAT happened in tech today ?"

Every morning and evening, I track the biggest AI, tech and cyber incidents. Breaches, zero-days, rogue AI agents, model launches, supply chain attacks, the full masala.

Then I compress all of that chaos into short briefs that a normal human can actually read.

No 40-page reports. No corporate bakwas. Just: what happened, why it matters, and what you should LEARN from it.

Because honestly, reading 200 news articles a day is not a personality. I tried. It is just a headache with extra steps.

## What is inside ?

**Briefs**

10 AM brief covers the past full day. 4 PM brief covers what happened after that. Sunday gets a Top 20, because even incidents need a weekly ranking.

Right now this repo has 332 briefs and 1,711 stories. Yes, I counted. No, I do not have a normal hobby.

Stories are ranked best first. The scary ones get marked **M.IMP.** , the famous disruptive ones get **Important**. If everything is important, nothing is important. Simple maths.

**Lessons**

35 generic lessons. No company names, no drama, just the pattern behind the incident.

Like, "never trust input", "patch fast", "your API key is not a decoration, protect it". That type of thing.

**Learnings**

14 full case files of the most critical incidents. NemesIIS, Binance, eMudhra, ARTEX, TURNTAG and friends.

Written in very simple English, because I am a student, not a CISO with 20 years of experience and a suit.

What happened, root cause, what control failed, how to detect it, how to prevent it, and one viva question at the end. Exam preparation and internship preparation in one place. Two birds, one repo.

## Folder structure

Proper JSON, proper folders. I was asked very seriously about this, so here it is :

```
.
├── index.html          # the website shell, fetches data live
├── README.md           # you are here, congrats
└── data/
    ├── briefs.json     # all briefs, newest first
    ├── lessons.json    # 35 generic lessons
    ├── learnings.json  # 14 critical incident case files
    └── manifest.json   # counts, M.IMP./Important keys, topics
```

All data is plain JSON. No database drama, no login, no "sign up to continue reading". Take the JSON, build your own thing, I will not even ask for chai in return.

`briefs.json` entries look like : `id, date, time, type, title, stories[]`

Each story has : `key, headline, points[], learn, topics[], cves[], explainers[], mimp, important`

## How does it update ?

Automatically. Obviously.

I update my internal briefs workspace once. A script exports the data, secret-scans it (no keys, no tokens, no personal stuff, I am not THAT careless), pushes it to this repo, and the live site fetches the fresh JSON from here.

One update, both sides done. I do not manually copy-paste anything, because manual work is where mistakes and laziness both live.

Live endpoint, one more time, in case you scrolled fast : **https://manthanlabs.cv/Daily-Briefs**

## Who made this ?

Manthan Darji. Computer Engineering student, GEC Rajkot. Cyber + AI is the bet.

I read the incidents so you do not have to read ALL of them. You just read the brief, learn the lesson, and go back to your life.

And if a brief ever saves you in a viva or an interview, remember : it started here, at 10 AM, with too much curiosity and not enough sleep.

Code is cheap. Prove it is secure.
