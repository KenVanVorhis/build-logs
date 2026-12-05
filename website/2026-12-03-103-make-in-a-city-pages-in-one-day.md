---
id: BL-20261203-07
date: 2026-12-03
entity: [Prometheus Exotics]
system: website
status: shipped
builds_on: [BL-20261201-14]
video: https://www.youtube.com/watch?v=nCGkfXo9rDE
articles:
  linkedin:
  x:
---

# 103 make-in-a-city pages built, written, linked and published in one day

## What was built

A new page type on my rental website for searches that name a make and a place together, like "Lamborghini rental Newport Beach". The site already had a page for every make and a page for every region and city, and neither was built for the two together. On December 3, 2026 the new type went from an empty template to 103 live pages.

- **The template.** An exact copy of the make page template, which had been rebuilt the day before. 13 sections, 366 elements, 117 classes and 19 interactions.
- **The facts on each page.** A car count, a day rate range and a deposit for that make in that place, stored as fields and recomputed by a script.
- **The copy.** A top line, an overview with links, a section on where people take the car, a meta title and description and 5 FAQs on each of the 103 pages.
- **The structured data.** One graph per page with the page, the rental service, the price offer, the FAQ and the breadcrumb.
- **The links in.** A make strip on 40 location pages and 5 region pages that now points at these pages, and 441 new links in the text of 225 other pages.

## How the pieces connect

1. Each new page belongs to one make and one place. The place text is its own, and the make facts and photos come through its link to the make.
2. The car grid on a page is filtered by the make and by the region, so the page lists only the cars for that search.
3. The car count, price range and deposit are computed from that same set of cars. The page shows them as bubbles at the top, and the structured data states the same numbers from the same fields.
4. Each page links up to its city page, or to its region page when it has no city, and its breadcrumb ties it back to its make page.
5. The place pages link down to the make pages for their own place, and the blog and the other page types link in from sentences that name that make in that place.

## Steps

1. Copy the make page into the new template in the Webflow Designer and map every old element to its new copy, 366 of 366.
2. Re-attach the 19 interactions to the new elements and delete the old layout.
3. Bind 30 elements so the place text comes from the new item and every make fact comes through the make.
4. Rebuild the car grid with a make filter and a region filter, and add a card that links up to the city or region page.
5. Write the rule for the three facts as a script and check that it reproduces the bubbles already on all 17 make pages. Then run it for each of the 103 pages and store the results.
6. Build a research packet for every page from the site's own data and the research already held on each region, each car and each occasion.
7. Write one shared brief and run seven AI writers in parallel, grouped by place so that pages sharing a place stay apart.
8. Check every page by script for the copy rules and for overlap between every pair of pages, and rewrite the lines that fail.
9. Publish all 103 pages and check each address, each link in the overviews and the sitemap on the live site.
10. Add six more stored fields so the structured data can carry the make, the place and the low and high price as real values, then write the graph on the template.
11. Rebuild the make strip on the place pages so each card goes to the make page for that place, and falls back to the general make page when there isn't one.
12. Crawl the live site and map every link inside page text. 732 addresses and 2,361 existing links.
13. Give each new page a link budget by demand, in four tiers of 10, 6, 4 and 3 links.
14. Have AI writers place each link by reading the sentence. On blog posts they wrapped words that were already there, and on the site's own pages they added a short guide sentence. A script checked every field before it was written back.

## What broke and how it got fixed

- **The Designer refused the paste between templates.** The copied interactions carried the source page's ID. Pointing the IDs at the destination page let the paste land, and the triggers were then re-attached to the new elements.
- **Lists whose source was set through the API refused filters in the Designer.** Fresh lists were created with the source and filter set in the Designer, and the cards were moved in.
- **The full-page copy emptied every list's card template.** Each card was copied back from the make page.
- **Every page for one make showed the make's top price.** The cars in one region topped out lower than the make as a whole. The three facts now come from the cars that page lists.
- **The make pages didn't agree on how a price range was built.** One used available cars only and another used every listed car. The rule was pinned down first, which is to count every car listed and price only the available ones. That rule matches all 17.
- **The writers kept opening the place sections with a claim about our own rental data that nothing backs.** The same pattern repeated across pages. 57 lines were rewritten as plain descriptions of the place.
- **Structured data can't read a linked field, and an offer price has to be a bare number.** A price range typed as text isn't valid. The numbers are stored separately from the same source rows.
- **A card link set through the API rendered as an empty link.** Setting it in the Designer fixed it.
- **One AI writer cleared a shared output folder in the middle of the link run.** Every batch was rebuilt from its saved script and checked again.
- **133 planned blog links were dropped.** No sentence in those posts really tied the car to the place. 8 weak links were removed in review.

## The design choice worth copying

Fix the template once before you multiply it. The make page had just been rebuilt, so copying it gave 103 pages that work on the first day. The other half is that every number on a page is computed from the same cars the page lists, so the bubbles, the copy and the structured data can't disagree.

## Not proven yet

All 103 pages were confirmed live by a crawl on December 4, 2026. Nothing has been measured after that. Indexing is expected over the following couple of weeks and ranking results in about 1-2 months. One of the 103 pages has no link from page text yet. 52 blog posts have nothing linking to them, and the new template has no social share image. The site is now close to 800 pages, and I don't know yet whether that spreads its authority too thin.

## Tools

Claude, Webflow.
