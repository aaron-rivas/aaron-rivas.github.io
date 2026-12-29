---
# ===================== PROJECT SETTINGS (edit these) =====================
published: true

title: Breaking Down PVA with Chlorine
order: 5
summary: An organic chemistry study of whether chlorine can cut the polyvinyl alcohol chain in dried school glue, checked by NMR.
description: An organic chemistry study of whether chlorine can cut the polyvinyl alcohol chain in dried school glue, checked by NMR.   # search and link previews; keep the same as summary
date_range: Fall 2025
award: ""
tags: [Organic synthesis, NMR, Polymer chemistry, Lab safety]

thumbnail: "/assets/img/pva-degradation/thumb.jpg"
hero_image: "/assets/img/pva-degradation/scheme.svg"
hero_alt: "Proposed reaction: a PVA chain and chlorine give one chain end with a methyl ketone and one with an aldehyde"
youtube_id: "zRr_kYea74c"
youtube_vertical: true        # portrait player for YouTube Shorts

role: "Solo project. I built the apparatus, ran the reactions and analyzed the products by NMR."

gallery: []
# ==========================================================================
---

## The question

Polyvinyl alcohol (PVA) is the water-soluble polymer in school glue, films and coatings. Its backbone is a chain of carbon-carbon bonds, which makes it hard to break into smaller molecules.

I tested whether chlorine could cut that backbone. In the proposed reaction, shown below, each cut leaves two new chain ends: a methyl ketone and an aldehyde. Those groups have distinctive NMR signals, so the products could be checked directly.

![Proposed reaction: a PVA chain and chlorine give one chain end with a methyl ketone and one with an aldehyde](/assets/img/pva-degradation/scheme.svg)

## The experiment

- **Sample:** PVA film from dried school glue, cut into thin strips and partly dissolved in deuterium oxide (D<sub>2</sub>O).
- **Reaction:** chlorine was generated in a separate flask and passed straight into the PVA solution, so the gas never had to be stored or transferred.
- **Safety:** chlorine can be fatal if inhaled, so all of the work was done in a fume hood, with the gas produced slowly and watched throughout.
- **Workup:** the mixture was shaken with deuterated chloroform to separate water-soluble and organic products, then analyzed by NMR.

<div class="photo-pair">
  <figure><img src="/assets/img/pva-degradation/generator-flask.jpg" alt="Round-bottom flask filled with yellow-green chlorine"><figcaption>Chlorine forming in the lower flask</figcaption></figure>
  <figure><img src="/assets/img/pva-degradation/reaction-flask.jpg" alt="Bent glass tube leading into a small flask"><figcaption>A bent glass tube carries the gas into the PVA solution</figcaption></figure>
</div>

## Improving the apparatus

The first version used a small two-neck flask with the joints simply seated together. The final version has a larger flask, a Claisen adapter that gives the gas its own path out, and clips holding the glass joints closed.

<div class="photo-pair">
  <figure><img src="/assets/img/pva-degradation/apparatus-v1.jpg" alt="First apparatus, built around a small two-neck flask"><figcaption>First version, October 2025</figcaption></figure>
  <figure><img src="/assets/img/pva-degradation/apparatus-final.jpg" alt="Final apparatus with a larger flask, Claisen adapter and blue joint clips"><figcaption>Final version, November 2025</figcaption></figure>
</div>

## What the NMR showed

![Four stacked proton NMR spectra of the product, from 11 to -1 ppm](/assets/img/pva-degradation/nmr.png)

- The sharp peaks near 0, 4.7 and 7.3 ppm match the reference standard, residual water and chloroform, not products.
- The broad signals near 4.0 and 1.6 ppm are where the PVA backbone appears, so intact polymer was still present.
- No clear aldehyde peak appears between 9 and 10 ppm.

The spectra don't confirm the proposed cleavage. Any products were either below what this measurement could detect or formed by a different route.

## What I'd do differently

- Run untreated PVA under the same conditions as a control
- Start from pure PVA, since school glue contains other ingredients
- Measure chain length before and after, which would show backbone cuts even without a clear end-group signal
