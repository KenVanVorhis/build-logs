---
id: BL-20261201-14
date: 2026-12-01
entity: [Prometheus Exotics]
system: website
status: shipped
builds_on: []
video: https://www.youtube.com/watch?v=0qKJFInUcZk
articles:
  linkedin:
  x:
---

# The answers moved to the top of every page, and a map of the searches where my own pages compete

## What was built

Two months after my rental website was rebuilt, the search data was read back against the plan, and two sets of fixes came out of it between November 28 and December 1, 2026.

- **Facts at the top of the page.** The 17 make pages now open with the number of cars, the price range per day, the minimum deposit, the miles per day and the age rule, as small bubbles under the main heading. The opening paragraph on all 238 car listings was rewritten as two sentences an AI can lift. 74 model pages now open with how many of that model there are, which trims, where they sit and what they suit.
- **A pricing card that carries only prices.** The fee for extra miles was in the database and shown nowhere. It took the place of the included miles on the pricing card, and the miles moved up to the stat bubbles.
- **A map of competing searches.** Every search where two or more of my own pages split the impressions on Google. 290 searches, which is 45% of all impressions on searches that don't name the company.
- **Three fixes from the map.** A link from every make page to its price guide, two location pages folded into the stronger page they were taking searches from, and the copied blocks taken off 40 location pages.

## How the pieces connect

1. Every number at the top of a page comes from a field, and the fields are filled from the live listings. No price is typed into a sentence.
2. The same facts are written into the structured data of the listing and model pages, so a crawler that runs no scripts gets them too.
3. The deposit sits on the one shared car card, which put it on 14 kinds of page at once.
4. The site plan gives every search one page that should own it. The map compares that plan with the page Google really showed.
5. Where the wrong page won, the fix depended on the pages. Two pages that answered the same question became one. Two pages that answered different questions stayed, and links now show which one is the main page.

## Steps

1. Read four page types side by side with a newer competitor's pages, as raw text, the way an AI reads a page. The facts were already on my site but they sat late. On a make page the price range came about 1,300 words in.
2. Read all 238 live listing pages and group the price, deposit and miles by make. Create the fields and fill all 17 makes.
3. Put the facts under the main heading on the make pages. Rewrite the listing openings by script from each car's own regions and occasion tags, and compute the model page openings from the listings.
4. Read the same four pages again after the build. On the make page the price range moved from about word 1,300 to word 18.
5. Export three months of Google Search Console data to BigQuery and query every search that doesn't name the company.
6. Mark a search as a conflict when two or more pages each hold at least 5 impressions and 10% of that search's impressions.
7. Give each search the page the site plan assigns to it. That page led on 117 of the 290, lost to another page on 56 and didn't show at all on 98.
8. Fix one. Price guides for single models were outranking the make's own price guide on make price searches. The make pages are linked from every page's menu and linked to no blog post, so each one now ends with a sentence that links to its make's price guide.
9. Fix two. A location page named for a local nickname got 1,071 of its 1,328 impressions in 90 days on its region's searches and 4 on its own towns. It now redirects to the region page. A second location page, for a small area inside a larger city, redirects to that city's page.
10. Fix three. Two sections were 94-99% the same on all 40 location pages. They came off, and the blog lists on each page now show posts from that page's own region.

## What broke and how it got fixed

- **The first idea was hidden text for AI readers.** It was dropped, because Google treats hidden text as spam and AI fetchers read the visible page.
- **The first facts block was a separate card.** It was narrower than the section above it and repeated a card lower on the page. The facts moved into the top section as bubbles.
- **The stored car count was stale on 11 of the 17 makes.** The counts were corrected from the live listings.
- **Prices typed into paragraphs had drifted from the real prices.** That is where the rule came from that every number comes from a field.
- **55 old listing openings named a base that didn't match the page heading.** The new openings take the region from the heading and the other regions from the page's own cards, so they can't disagree.
- **Trim names in the database were inconsistent.** The trims on the model pages were curated by hand.
- **The site builder refused to unpublish the two location pages.** Other pages still referenced them. The references were cleared and published first, and then both pages came down.
- **The overlap measure didn't move after the first trim.** Location pages still shared a median of 46% of their text with their region page. Removing two more blocks took it to 35%.

## The design choice worth copying

Decide which page owns each search before you look at the data, then let the data check the plan. When two of your own pages compete, ask whether they answer the same question. If they do, fold one into the other with a redirect. If they answer different questions and both get cited, keep both and use internal links to show which one is the main page.

## Not proven yet

The three fixes from the map went live on December 1, 2026, and the positions get read again 3-4 weeks later. No change in rankings has been measured. The redirect is expected to cause a wobble on the larger city's searches while Google moves the old page's rankings across. When the pages were read again after publishing, the region pages and the homepage still stated the deposit and the age rule late or not at all. The page assigned to each search came from the site plan and was assigned by AI, and I haven't reviewed every one. The monthly check of the map is manual. If the make price guides still trail the model guides, the next step is a link near the top of each model guide.

## Tools

Claude, Webflow, Google Search Console, BigQuery, Semrush.
