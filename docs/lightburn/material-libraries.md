---
title: "OneLaser LightBurn Material Libraries"
description: "Download official OneLaser LightBurn .clb material libraries for 38W RF, 55W, 80W, 100W, 130W, and 150W tubes, then load them as starting points and test on scrap."
---

# OneLaser LightBurn material libraries

I compiled OneLaser's official material charts into LightBurn `.clb` libraries, one file per tube wattage. Load the file that matches your laser, then treat every entry as a **starting point**. Tube age, focus, lens, alignment, and material brand all change the result.

<div class="bb-cta bb-cta--compact" markdown="1">
**Course:** [Libraries get you in the ballpark — Master LightBurn shows you how to test, save, and reuse settings.](https://course.beardedbuildsco.com/master-lightburn?utm_source=wiki&utm_medium=cta&utm_campaign=material-libraries)
</div>

!!! warning "Test on scrap first"
    These numbers are OneLaser's published starting points. Run a scrap test on *your* machine before a finished piece. The method is on [finding your settings](../materials/starter-settings.md).

**Credit:** Settings from [1laser.com](https://www.1laser.com/pages/laser-cutter-engraving-settings-for-different-materials){: target="_blank" rel="noopener" }, compiled by Bearded Builds.

## Download a library

Pick the file for the **tube you are firing**. Hybrid machines need the matching file for each tube.

| File | Tube | Machines | Entries | Download |
| --- | --- | --- | ---: | --- |
| `OneLaser-38W-RF.clb` | 38 W RF | XRF, VertiGO, Hydra RF tube | 49 | [Download 38W RF](../downloads/onelaser/OneLaser-38W-RF.clb){: download } |
| `OneLaser-55W.clb` | 55 W glass | XT | 55 | [Download 55W](../downloads/onelaser/OneLaser-55W.clb){: download } |
| `OneLaser-80W.clb` | 80 W glass | Hydra / Cobra | 60 | [Download 80W](../downloads/onelaser/OneLaser-80W.clb){: download } |
| `OneLaser-100W.clb` | 100 W glass | Hydra / Cobra | 62 | [Download 100W](../downloads/onelaser/OneLaser-100W.clb){: download } |
| `OneLaser-130W.clb` | 130 W glass | Hydra / Cobra | 62 | [Download 130W](../downloads/onelaser/OneLaser-130W.clb){: download } |
| `OneLaser-150W.clb` | 150 W glass | Hydra / Cobra | 61 | [Download 150W](../downloads/onelaser/OneLaser-150W.clb){: download } |

OneLaser has **not** published official sheets for the **70 W RF** (Hydra Gen2 Pro) or the **90 W Cobra 8**, so those libraries were not built. If you run one of those tubes, start from a nearby wattage only as a rough seed, then build your own grid.

Direct files:

- [OneLaser-38W-RF.clb](../downloads/onelaser/OneLaser-38W-RF.clb){: download }
- [OneLaser-55W.clb](../downloads/onelaser/OneLaser-55W.clb){: download }
- [OneLaser-80W.clb](../downloads/onelaser/OneLaser-80W.clb){: download }
- [OneLaser-100W.clb](../downloads/onelaser/OneLaser-100W.clb){: download }
- [OneLaser-130W.clb](../downloads/onelaser/OneLaser-130W.clb){: download }
- [OneLaser-150W.clb](../downloads/onelaser/OneLaser-150W.clb){: download }

## Load a `.clb` file in LightBurn

1. Open LightBurn and make sure the **Library** window is visible. If it is hidden, turn it on under **Window → Material Library**.
2. Click **Manage Library**.
3. Click **Load**.
4. Choose the `.clb` file that matches your tube wattage.
5. Select a material entry, then **Assign** it to the current layer (or double-click the entry, depending on your LightBurn version).

Keep your own tested library separate from this starter file. After a grid lands on a winner, save that result with **Create new from layer** and a name that includes machine, wattage, lens, and material.

![The LightBurn Material Library window with labels on Select Library, Assign, Create new from layer, and Manage Library](../assets/lightburn-basics/lightburn-material-library.webp){ loading=lazy }

*The Material Library window. Use Manage Library → Load to bring in a `.clb` file.*

## How to read an entry

- Material folders use OneLaser's official names (Plywood, Birch Ply, Acrylic, and so on).
- Thickness folders are in millimetres (`3.00mm`) when the official sheet lists a cut thickness.
- Surface jobs (engrave / stamp engrave) use LightBurn's **No Thickness** title (`Engrave` or `Stamp Engrave`).
- The description is built from the official row, for example:
  - `Engrave - 350 DPI - Air low`
  - `Cut - 2.0in lens - Air high`
  - `Stamp Engrave - 400 DPI - Air high`

## Practical notes

- **Lens focal length** (1.5", 2", 2.5", 4") is written into each cut description. LightBurn does not store lens as its own cut-setting field, so check the description before you assign the entry.
- **Air pressure:** LightBurn only stores air assist on or off. Every entry turns air assist **on**. Low vs high is recorded in the description only. Set the machine to match — typically low for engraving, high for cutting.
- **Speed** is stored in mm/s, matching OneLaser's sheet.
- **Passes:** the official sheet does not list passes. Every entry uses one pass. Add a pass on scrap if a cut does not go through.
- **Not-rated rows** marked `x` on the official sheet were left out. A missing thickness usually means OneLaser marked it as not rated for that tube.
- **55 W rubber stamp engraving and 55 W glass engraving** list **110%** max power on OneLaser's sheet. That value is preserved as published. LightBurn or the controller may clamp it to 100%. Test carefully.

The official charts live on OneLaser's [cutter and engraving settings page](https://www.1laser.com/pages/laser-cutter-engraving-settings-for-different-materials){: target="_blank" rel="noopener" }. Wattage-specific knowledge-base copies include [38 W RF](https://www.1laser.com/blogs/knowledge/laser-settings-38w){: target="_blank" rel="noopener" }, [55 W](https://www.1laser.com/blogs/knowledge/laser-settings-55w){: target="_blank" rel="noopener" }, [80 W](https://www.1laser.com/blogs/knowledge/laser-settings-80w){: target="_blank" rel="noopener" }, [100 W](https://www.1laser.com/blogs/knowledge/laser-settings-100w){: target="_blank" rel="noopener" }, [130 W](https://www.1laser.com/blogs/knowledge/laser-settings-130w){: target="_blank" rel="noopener" }, and [150 W](https://www.1laser.com/blogs/knowledge/laser-settings-150w){: target="_blank" rel="noopener" }.

## After you load a library

1. Confirm focus, origin, and air assist.
2. Assign the closest entry.
3. Run a small test on scrap from the same batch you will sell. See [finding your settings](../materials/starter-settings.md).
4. Save *your* winning numbers in your own Material Library.

Setup walkthroughs: [OneLaser X-Series](../reference/onelaser-x-series-setup.md) · [OneLaser Hydra](../reference/onelaser-hydra-setup.md) · [OneLaser Cobra](../reference/onelaser-cobra-setup.md). LightBurn basics, including the Library window, are on [LightBurn basics](lightburn-basics.md).

<div class="bb-cta bb-cta--mid" markdown="1">
**Want this to click faster?** [Master LightBurn](https://course.beardedbuildsco.com/master-lightburn?utm_source=wiki&utm_medium=cta&utm_campaign=material-libraries) walks the tools and workflows step by step — lifetime access, one clear path.
</div>

## Related reading

- [Finding your settings](../materials/starter-settings.md)
- [LightBurn basics](lightburn-basics.md)
- [What you can laser](../materials/what-you-can-laser.md)
- [OneLaser X-Series setup](../reference/onelaser-x-series-setup.md)
- [OneLaser Hydra setup](../reference/onelaser-hydra-setup.md)
- [OneLaser Cobra setup](../reference/onelaser-cobra-setup.md)

## Go further

<div class="bb-cta" markdown="1">
<p class="bb-cta__eyebrow">Primary next step</p>

### Master LightBurn

Structured LightBurn training from Bearded Builds — skip the scattered YouTube rabbit holes. Lifetime access with updates.

[**View the course →**](https://course.beardedbuildsco.com/master-lightburn?utm_source=wiki&utm_medium=cta&utm_campaign=material-libraries){: .bb-cta__btn }

Also: [Shop custom plaques](https://beardedbuildsco.com) · [YouTube](https://www.youtube.com/@BeardedBuildsCo) · [Course hub](https://course.beardedbuildsco.com?utm_source=wiki&utm_medium=cta&utm_campaign=material-libraries-hub) · [1laser.com/BEARDEDBUILDS](https://1laser.com/BEARDEDBUILDS)
</div>

!!! note "Disclosure"
    Bearded Builds Co is a OneLaser partner. Use my partner link [1laser.com/BEARDEDBUILDS](https://1laser.com/BEARDEDBUILDS) and code `BEARDEDBUILDS`. OneLaser links include my referral, and I may earn a commission at no extra cost to you. Settings on this page come from OneLaser / 1laser.com and are starting points only.
