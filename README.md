# HIV Immunisation Trials Tracker

Active and passive immunisation: vaccines and antibodies in clinical trials.

Public page: https://app.origenaconsulting.fr/

Created by Roger Tatoud, [Origena Consulting](https://origenaconsulting.fr). Corrections: info@origenaconsulting.fr

The tracker lists HIV vaccine and antibody trials that started in 2020 or later, or were still running in 2020. It is planned to be updated every month.

## Files

- `index.html`: the page. It needs no build step and no outside libraries.
- `logo.svg`: the logo of Origena Consulting, shown in the footer.
- `icon.png`: the icon in the browser tab.
- `data/trials.json`: the trials.
- `data/products.json`: the products tested.
- `data/timeline.json`: the 12 key efficacy trials of the timeline. Six of them ended before 2020 and are not counted in the tracker.
- `CNAME`: the public address, used by GitHub Pages.
- `data/meta.json`: the update date, the dates of the last registry check and of the one before it, and the list of changes.
- `data/map.json`: the country outlines.

## View it on your computer

The page loads its data from the `data` folder, so opening `index.html` directly will not work. Start a small local server in this folder:

    python3 -m http.server 8000

Then open http://localhost:8000.

## Visitor statistics

The public page counts visits with Umami, without cookies. Downloads of the list are counted too. Searches and filters are not sent. Visitors can refuse in the About section. Copies on another address are not counted.

## Sources

- ClinicalTrials.gov, WHO International Clinical Trials Registry Platform (ICTRP), EU Clinical Trials Register, EU Clinical Trials Information System (CTIS).
- Products and results: LAPaL, DailyMed, PubMed, conferences and, where stated, sponsor press releases.
- Country outlines: Natural Earth (public domain), through the `world-atlas` package.

WHO is not responsible for how its data are used or presented here. The page is for information. It is not medical advice.

## Terms of use

This tracker is free to consult for information, research and education. It may not be sold, or used in a commercial product or service, without prior written permission from Roger Tatoud.

The trial data come from public registries, which have their own terms of use. Anyone who reuses the data must follow those terms. In particular, WHO does not allow commercial or promotional use of data from its trials platform.

The information is provided as it is, without any guarantee that it is complete or up to date.
