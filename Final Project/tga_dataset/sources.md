# Sources and method

## Sources
- English Wikipedia articles "The Game Awards 2014" to "The Game Awards 2025" (CC BY-SA 4.0). Revision ids and SHA-256 hashes: raw_manifest.csv.
- Wikidata items linked from those articles (CC0 1.0), read with the wbgetentities API on 16 November 2026 (JST).

## Method
1. Parsed the winners-and-nominees tables of each article: category headers, winner lines (bold, double dagger, or the single top bullet used for fan-voted and honorary awards), nominee lines, the ranked 2019 Player's Voice list, struck-through nominations, credits, performer roles and esports affiliations.
2. Resolved all 952 linked Wikipedia titles to Wikidata items; a repeated unlinked mention of a game takes the item of its linked mention.
3. Joined Wikidata properties P31, P136, P178, P123, P400, P408, P404, P495, P179, P577, P444 (OpenCritic Top Critic Average and Critics Recommend), P1733, P5794 and P2864.
4. Sorted nominees alphabetically within each category and built a ceremony-based split.

## Checks
- Every non-honorary category race has exactly one winner.
- For all twelve ceremonies, the most-nominated games and counts in the infobox match the nominations counted here (2019: Death Stranding 10; 2020: The Last of Us Part II 11; 2025: Clair Obscur: Expedition 33 13).
- The most-awarded games and counts match for every year except 2015, where the infobox adds Developer of the Year (CD Projekt Red) to The Witcher 3's two game wins.
- All twelve Game of the Year winners checked by hand.

## Licence
CC BY-SA 4.0. Attribution: Wikipedia contributors (The Game Awards 2014-2025 articles) and Wikidata.
