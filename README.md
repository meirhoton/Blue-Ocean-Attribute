# Plush Strategy Canvas: Jellycat and four rivals

A Blue Ocean Strategy Canvas built from customer reviews. It compares Jellycat with Squishmallows, Build-A-Bear, Steiff and GUND on attributes that came from what customers actually wrote.

**Live tool:** replace this line with your GitHub Pages link, for example `https://YOUR-USERNAME.github.io/YOUR-REPO/`

## What it does
- Loads 108 reviews that were read on their source pages (collected 2026-11-30). Each review has a source link, an ID or reviewer name, a date, a short summary in my own words, and codes.
- Each review is coded positive, mixed or negative for every attribute it discusses.
- Score = 10 x (positive + 0.5 x mixed + 1) / (mentions + 2). A brand with fewer than 3 mentions on an attribute shows N/A.
- Draws the Strategy Canvas, lists parity, gap and weak-spot findings, and gives a recommendation for Jellycat.
- Lets you edit codes, add reviews and regenerate everything. Edits are saved only in your own browser.

## Files
- `index.html`: the whole tool. It is self-contained and the dataset is embedded in it.
- `data/dataset.json`: the same dataset as a standalone file, for reference.

## Sources and limits
- Jellycat, Build-A-Bear and Steiff come from Trustpilot company profiles. Squishmallows comes from Best Buy and GUND from Walmart product pages, so service, delivery and ordering are N/A for those two.
- The sampling rule, exclusions and every source link are shown on the page.
- The coding was done by an AI (Claude) and has not been checked by a second person.
- Reviews are a self-selected sample and are not statistically representative.
- Review text is not reproduced. The dataset holds summaries, links and brief quotes only.
