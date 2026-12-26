# news-rag: querying the press in three languages

*[Version française](README.md)*

**A RAG system that collects French, English and Albanian news every day
and answers questions in French, citing its sources.** It runs in
production on AWS and feeds its corpus automatically twice a day.

![A question about Christmas asked over 421 articles, and the answer with its source references (interface in French)](images/reponse.png)

*Question asked (in French): "How is Christmas celebrated in different
countries?", over 421 articles from 8 outlets published from 1 to 26
December 2026, selected by the "Noël" (Christmas) filter. Each `[#n]`
reference points to one of these articles.*

## Why this project

The same event is not told the same way in Paris, Tirana or Doha. The tool
serves five uses:

- **Follow the news from several countries every day**, in one place. The
  sources come from France, Switzerland, Albania, the United States, Qatar
  and Russia.
- **Follow a topic over time**, by gathering the articles published over
  several weeks or months.
- **Compare versions of the same story** across countries and outlets: what
  each one claims, the figures it gives and what it leaves out.
- **Read without a language barrier.** The question is asked in French, and
  the answer also draws on articles in English and Albanian.
- **Go back to the source.** Every statement points to its article, so it
  can be checked.

The project also had a professional goal: to take an artificial
intelligence system beyond the prototype, into real production use. This
covers cloud deployment, feeding the corpus automatically twice a day,
quality checks, backups, cost control and documenting every decision.

## The corpus

The corpus focuses mainly on **geopolitics** and **finance**:
international relations, conflicts, diplomacy, elections, markets,
companies and economic policy. It brings together 8 news outlets from 6
countries, in French, English and Albanian: general news outlets,
international news channels, an American business and financial daily, and
Albanian outlets, including an investigative site. National and regional
news is also included, as a complement. Sections outside this scope, such
as sport or opinion, are excluded.

## What the system does

1. **Choose the articles.** The user selects outlets and a period, then
   types a topic. The matching articles appear in a list that can be
   adjusted by ticking or unticking each article.
2. **Ask a question.** The model answers only from the selected articles,
   and every statement points to one of them.
3. **Summarise a period.** One button produces a detailed summary of the
   news for the chosen outlets and period. Without a filter, it goes
   through every article using its title and first lines; with a filter,
   it reads the ticked articles in full. Every article used is cited, which
   makes it possible to catch up on several days of news in a few minutes:
   398 articles were summarised in three minutes during acceptance testing,
   all of them cited.

The same topic thus brings up articles from several countries and in
several languages. The answer sets them side by side and flags where their
information differs.

## Key figures

*Measured in December 2026.*

| Area | Measure | Value |
|---|---|---|
| Corpus | Searchable articles, in 3 languages, from 8 outlets | **24,307** |
| Search | Relevant articles found by the topic search, over 20 topics | **92%**, the search covering the whole corpus; related articles, shown unticked in the list, can be added with one click |
| Answers | Citations pointing to an article that was not provided | **0** out of 9,072 |
| Answers | Faithfulness to sources, measured with Ragas on 24 reference questions | **0.80** out of 1 |
| Operations | Automatic corpus feeds completed since 18 November | **75** |
| Operations | Automatic checks on each corpus feed | **205** |
| Operations | Rollback to the previous version | **under one minute** |

## Topic search

This is the core of the system: an answer is only as good as the articles
it is given. A topic typed in French must find articles written in English
and Albanian, including those that never name it.

**1. Expand the topic into three languages.** Claude translates the input
and expands it to related forms and names. Each word list is searched in
the articles of its own language. Two operators combine topics:
`Christmas | New Year` (either one), `tourism + Albania` (both).

**2. Rank by relevance.** First come the articles that carry the topic in
their title, then in their first lines, then those that mention it at
least four times further on. These are ticked. Articles that mention it
only two or three times remain visible, but unticked.

**3. Catch the articles that do not name their topic.** When it arrives,
each article is indexed by Claude: one to five topics, taken from a list
built from the news sites' own keywords, and the places it covers. At
search time, Claude picks the topics from this list that match the query.

**4. Measure.** To find out what the search misses,
every article in the corpus (22,719 articles at the time of measurement)
was judged by Claude, topic by topic. The comparison gives, for each topic,
the relevant articles found, those missed and those retrieved by mistake.
Over 20 topics, the search finds 92% of the relevant articles.
Five of these topics were kept aside for the final measurement: the search settings had
never seen them.

**Why this method.** RAG systems often re-rank their candidates with a
cross-encoder, a model that rereads each article together with the query.
On the production server (2 CPUs, no GPU), this re-ranking is estimated at
1 to 4 minutes per 100 candidate articles. The topic search ranks articles
by where the terms appear in the text, without that computation.

The articles are also split into chunks and embedded with a multilingual
model (bge-m3, in PostgreSQL with pgvector). This semantic search
pre-selects the topics offered to Claude, and serves the reference
questions that evaluate the system on each corpus feed. The mode in use,
vector rather than hybrid, is the one the measurements pointed to.

## Cloud architecture

The system runs on AWS, in the Paris region. The whole infrastructure is
described in a **CloudFormation** template (infrastructure as code): it
can be recreated identically from this file.

| AWS service | Role |
|---|---|
| **EC2** (t3.large, encrypted disk) | Hosts the Docker containers: collection, processing, database, API and interface |
| **EventBridge Scheduler** | Starts the machine before each of the two daily corpus feeds |
| **Lambda** and **API Gateway** | Password-protected web page that starts the machine on demand, under a domain name with an **ACM** certificate |
| **S3** | Keeps backups off the machine, encrypted and protected against deletion for 30 days (S3 Object Lock) |
| **CloudWatch** and **SNS** | Receive the machine's logs and send an alert if it stays on but stops writing |
| **IAM** | One role per use, limited to what is strictly needed: the machine uploads its backups without being able to read or delete them |

**Cost in line with use.** The machine only runs when it is needed. It
shuts itself down when no task is running, no session is open and no copy
to S3 is in progress. Each question also has a cap, and its duration and
cost are measured.

**A reduced attack surface.** Only the HTTPS port is open to the public,
behind Caddy and a password. Administrative access is restricted to a
single address. The database and the API cannot be reached from the
internet.

## How it works

### Twice a day: feed the corpus

```mermaid
flowchart LR
    A["1. Collect<br/>8 outlets"] --> B["2. Clean<br/>keep the useful text"]
    B --> C["3. Embed<br/>prepare the search"]
    C --> I["4. Index<br/>topics and places, by Claude"]
    I --> D["5. Back up<br/>off the machine"]
    D --> E["6. Report<br/>summary email"]
```

Steps 1 to 4 are each followed by a series of checks.

### For each question: answer and verify

```mermaid
flowchart LR
    Q["1. Question<br/>and chosen articles"] --> R["2. Read<br/>articles from database"]
    R --> S["3. Write<br/>with Claude"]
    S --> T["4. Verify<br/>the sources"]
    T --> U["5. Answer<br/>with its links"]
```

### Tech stack

| Role | Tools |
|---|---|
| Collection and processing | Python 3.12, Trafilatura |
| Data and search | PostgreSQL 17, pgvector, multilingual bge-m3 model |
| Answers and indexing | Claude, LangGraph, FastAPI |
| Interface | Streamlit, behind Caddy (HTTPS and password) |
| Evaluation | Ragas, reference questions, reference list judged by Claude |
| Deployment | Docker Compose, GitHub Actions |
| Cloud | AWS: EC2, S3, Lambda, API Gateway, ACM, EventBridge, CloudWatch, SNS, IAM, CloudFormation |

## Technical choices

### Systematic citation checking

The articles given to the model are numbered, and every statement must
point to one of them (`[#3]`). A program then checks that each cited number
matches an article that was provided; otherwise, a warning appears below
the answer. This comparison does not depend on a second model and always
gives the same result.

### Content checks at every step

A collection can finish without an error and still bring back nothing
useful: a site changes its layout, and the articles arrive empty. The
checks therefore look at **the content**: articles per source, text
length, delays, duplicates, missing publication days. The report arrives
by email after each corpus feed.

Every anomaly detected leads to a root-cause analysis and a code fix, for
example adapting the extraction of a site after a redesign of its layout.
Legitimate gaps, such as a day without publication, are documented as
exceptions.

### Operations without on-call duty

Every choice was weighed against one question: how would we find out if it
broke during the night? Silence must raise an alert just as an error does.
A summary email follows each corpus feed, and a CloudWatch alarm fires if
the machine stays on but stops writing.

### A single database

PostgreSQL holds the articles, the vectors, the index and the state of
each step. There is a single service to back up, restore and monitor. A
separate vector database would have added a service with no real need at
this scale.

### Security

The system processes uncontrolled external content, which it then passes
to a language model. The following measures follow from this:

- **Content isolation**: each article is passed to the model in a
  delimited, sealed block; any instructions it might contain are treated
  as quoted text.
- **Prompt injection detection**: on ingestion, each article is scanned
  for known patterns, in French, English and Albanian; any match is
  reported in the summary, without removing the article.
- **Least privilege**: one database account per component, limited to its
  own rights, and secrets distributed component by component.
- **Network segmentation**: the containers are spread over dedicated
  internal networks.
- **Supply chain**: Docker images pinned by digest, dependency scanning on
  every release.

### Backups verified by restore

Every backup is loaded into a temporary database before being declared
valid, then copied to S3. A full rebuild of the corpus from the archives
has been rehearsed.

## Continuous integration and deployment

Every code change goes through an automated verification pipeline (GitHub
Actions): code checks, scanning of libraries for known vulnerabilities,
tests, image builds, then a full feed of a small test corpus. Release to
production follows, after reading the verdicts of the latest backup. A
script restores the previous version in under one minute.

## Method

The project was run as a product, in two stages:

1. **A prototype**, in September and October 2026, to check that the idea
   held up.
2. **A production version**, built since November with a backlog, dated
   milestones and acceptance criteria written in advance.

Project management combines two approaches. A V-model frames both ends:
requirements written and acceptance criteria prepared before building,
then verification level by level. In the middle, building moves forward in
sprints, following a Scrum approach adapted to a single person. The backlog
is prioritised with the MoSCoW method (Must, Should, Could), and each item
is closed only against a strict Definition of Done.

Each milestone is dated and tied to **the proof required** to pass it. The
last MVP milestone is a proof of autonomy: **seven consecutive nights
without any intervention**. Every important decision is written down with
its reason.

The project was led from start to finish by its author, **assisted by
Claude Code** for writing the code: defining the requirements, making the
architecture decisions, testing each release and deciding what went into
production.

## Planned evolutions

What comes next has been thought through, not built: the rule is to remove
today what would be costly to undo tomorrow, without building
infrastructure for needs that are still uncertain.

- **Several corpora.** Corpora with different cadences (weekly, monthly,
  or dedicated to monitoring a topic) alongside the daily corpus. The
  notion of corpus already exists in the database schema; a new set of
  sources can be added without a redesign.
- **Real time.** Continuous collection, for alerts on followed topics. It
  will require a resident process, added alongside the scheduled pipeline
  without calling it into question.

## Code and data

The working repository is private because it handles copyrighted articles.
No article is published here. The code can be presented, and a demo given,
on request.

**Contact:** [LinkedIn](https://www.linkedin.com/in/ardit-karaboja/)
