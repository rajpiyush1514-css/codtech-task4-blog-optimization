# Blog post optimization notes — Urban Roots Cafe

**Intern ID:** `CITS7657` · Piyush Raj · CODTECH IT Solutions · Task 4

## Selected URL

Old: `/blog/top-cafes-you-must-visit/` (Aug 2023, ~380 words, no prices, no author).  
New: `/blog/best-cafes-in-faridabad/` with a **301**.  
Do **not** leave both live.

Chosen because it already aimed (badly) at the highest-volume non-brand term, the listicle format still matches the SERP, and a recipe rewrite would have been charming and the wrong business decision.

---

## SERP deconstruction (`best cafe in Faridabad`)

| Feature | Present? | Implication |
|---|---|---|
| Local pack / Maps | Yes, dominant | Send people to GBP and /contact/ |
| City listicles | Yes | Match format; beat them on freshness + first-hand notes |
| People Also Ask | Yes | H2s = the questions; first sentence must stand alone |
| Videos | Yes | One short courtyard / process clip, not a vlog |
| AI overview (intermittent) | Sometimes | Short factual sentences near the top |

Dominant intent is **not** “tell me a poetic story about coffee”. It is **help me choose a room for a specific job, in this city, this week**.

---

## Scorecard

![Scorecard](assets/fig18_blog_scores.png)

| Criterion | Old | New |
|---|---|---|
| Title tag | 35 | 90 |
| H1 / H2 hierarchy | 30 | 85 |
| Intent match | 40 | 88 |
| Word count / depth | 25 | 86 |
| Internal links | 15 | 80 |
| Images / alt | 20 | 84 |
| Schema | 0 | 75 |
| CTA | 20 | 82 |
| Readability | 55 | 88 |
| E-E-A-T | 30 | 78 |

Full sheet: `data/onpage_scorecard.csv`.  
Byline is **Ananya Mehta** (experience Google is asked to trust) with an intern editor credit.

---

## Keyword map

![Volumes](assets/fig17_keyword_volume.png)

Primary: `best cafe in faridabad`  
Secondary: `cafe in Sector 15 Faridabad`, `breakfast cafe Faridabad`  
Job terms: work-from · birthday · live music (each gets an H2 + a supporting URL)  
LSI: courtyard, filter coffee, high chair, open mic, millet bowl  
Brand: Urban Roots — mentioned, **not** pretended to be the only cafe in the city.

See `data/keyword_map.csv`.

---

## Information architecture

1. Title with year + jobs  
2. Opening 80 words + jump links  
3. What “best” depends on  
4. Quick map of Faridabad cafe neighbourhoods  
5. Best for working  
6. Best for Saturday breakfast with a child  
7. Best for a long evening table  
8. Live music this month  
9. Prices, timings, booking  
10. Labelled Urban Roots note  
11. FAQ (schema-ready)  
12. Updated date + author box + cluster links  

Target length 1,600–2,000 words — space for prices and first-hand notes, not a ranking spell.

---

## Topic cluster

![Cluster](assets/fig19_cluster.png)

Pillar in the centre. Eight supporting URLs (work-from, birthday, breakfast, vegan, monsoon, Sector 15 walk, brewing, latte-art workshop). Each supporting URL links back once and sideways to at most two siblings. Old posts: redirect, short editorial note + link up, or noindex.

12-post calendar: `data/editorial_calendar_12.csv`. Post 12 is a ritual: walk the pillar every six months and do not lie about `dateModified`.

---

## Schema, media, measurement

- Article + Person (Ananya) + FAQ (only real questions) + optional VideoObject.  
- LocalBusiness stays on the global template (Task 1) — do not duplicate.  
- Six original photos, each < 180 KB, English file names, job-describing alt. No stock lattes from other cities.  
- Measure at day 14 / 45 / 90: GSC impressions + position for primary and three job terms; snippet CTR; events to /contact/ /menu/ /email footer; staff tally of “I read the thing about the sockets”.  
- If invisible at day 45: check indexation and the 301 before rewriting the body.
