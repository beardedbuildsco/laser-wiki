---
title: "LightBurn Tutorial for Beginners: Setup to First Job"
description: "Learn LightBurn step by step: a beginner tutorial covering device setup, Start From and origin, layers, framing, test grids, and your first scrap job."
---

# Learn LightBurn: beginner tutorial from setup to first job

LightBurn is the design and control software a lot of diode, CO₂, fiber, and UV owners use to lay out, set up, and run jobs. If you're trying to learn LightBurn without burning through a stack of material, this page is the practical path: install, add your laser, understand where the job will land, run a scrap test, and save settings that work. It's not a replacement for the full manual. It's the order I'd teach it in the shop.

I run LightBurn every day on my OneLaser Hydra 13 (Gen 1, 130W glass tube plus a 38W RF). The workflow below is the same one I use whether I'm cutting plywood or engraving a plaque.

<div class="bb-cta bb-cta--compact" markdown="1">
**Course:** [This wiki gets you started — Master LightBurn takes you the rest of the way.](https://course.beardedbuildsco.com/master-lightburn?utm_source=wiki&utm_medium=cta&utm_campaign=lightburn-basics)
</div>

Confirm your controller is on LightBurn’s supported list before you buy a license. Device setup differs by DSP, GRBL, Ruida, galvo boards, and others.

## The beginner problems this page fixes

These are the things new LightBurn users fight with most. Each one has a section below.

- **Settings by trial and error** — burning scrap with random numbers instead of a test grid ([stop guessing settings](#stop-guessing-settings))
- **The job starts in the wrong place** — Start From and Job Origin ([where the job lands](#start-from))
- **Framing goes outside the bed** or doesn't match the burn ([frame before you burn](#frame))
- **Can't connect** to the laser ([connect and home](#connect))
- **Coming from LaserGRBL** and the power or speed is suddenly wrong ([switching from LaserGRBL](#from-lasergrbl))
- **SVG files import with extra lines**, logos need tracing, and photos look muddy ([artwork](#artwork))
- **Cut order** — parts drop before the engraving inside them is done ([cut order](#cut-order))

## What you need

- A LightBurn license appropriate for your controller class
- USB or Ethernet connection as your machine requires
- Correct **laser safety** setup before any beam fires ([ventilation and safety](../machines/ventilation-and-safety.md))
- Scrap material and a fire plan

## Step 1: Install LightBurn and add your device

1. Install LightBurn from the official LightBurn site on a computer that will stay near the machine.
2. Check your laser manufacturer's instructions first. Some provide a device profile or settings bundle to import instead of setting things up by hand.
3. The first time LightBurn opens, the **Devices** window appears. With the laser powered on and connected, **Find My Laser** scans for it. If it isn't found, or you don't have the laser yet, use **Create Manually**. You can get back to this window later with the **Devices** button in the **Laser** window.
4. Set the **work area** size to match the machine’s usable bed — measure if the marketing number is optimistic.
5. Set the origin to match your machine. LightBurn's docs note nearly all GCode (GRBL) machines use the **front-left** corner, while DSP machines usually use the corner they home to. A wrong origin shows up as mirrored or flipped output and is a top cause of “job outside the bed” confusion — see [common errors](../troubleshooting/common-lightburn-errors.md).
6. Only turn on auto-homing at startup if your machine actually has homing or limit switches.
7. Save the device profile with a clear name (`Shop CO₂`, `Diode garage`, …).

!!! tip "One computer, one truth"
    If two PCs control one laser, keep device profiles in sync or you will chase phantom offsets.

!!! note "Following a LightBurn tutorial and a button is missing?"
    LightBurn changes what it shows based on your device type (a galvo shows different controls than a gantry diode or CO₂), and **Beginner Mode** hides some options on purpose. If your screen doesn't match a video, check those two things before assuming something is broken.

## Step 2: Tour the workspace (just enough)

![The LightBurn 2.2 main window with numbered labels on the workspace grid, the Edit tools toolbar on the left, the Cuts / Layers window, the Laser window, and the color palette along the bottom](../assets/lightburn-basics/lightburn-workspace-overview.webp){ loading=lazy }

*The main LightBurn window. Docked windows can sit in different places on your screen.*

- **Workspace / Edit window:** the grid where you draw and place artwork; it represents your machine's bed
- **Edit tools:** select, draw, text, nodes
- **Cuts / Layers window:** each color is a layer with its own settings (power, speed, mode). Double-click a layer to open the full **Cut Settings Editor**
- **Laser window:** Frame, Start, Pause, Stop, Start From, Job Origin, and the Devices button
- **Library window:** your Material Library — saved settings you can reapply
- **Console window:** where GCode/GRBL machines show messages and errors (DSP and galvo controllers don't use it)
- **Move window:** jog the head and set a User Origin
- **Preview:** a simulation of exactly what LightBurn will send, including travel moves and an estimated time

![The LightBurn Move window with labels on Get Position, the Move to Position X and Y boxes with the Go button, the jog arrows with a Home button in the middle, and the Distance and Speed fields](../assets/lightburn-basics/lightburn-move-window.webp){ loading=lazy }

*The Move window: read the laser head's position, jump to an X/Y position, or jog the head.*

You do not need every tool on day one. You need layers, Start From, Frame, and Start.

## Step 3: Connect and home {#connect}

1. Power on the laser and any exhaust first, plus a chiller if your machine has one (order can matter — follow your manual). Desktop diodes and hobby/prosumer fiber are air-cooled, so they won't have a chiller.
2. Select your device in LightBurn and wait for a ready state.
3. Home the machine if your controller supports it.

If it won't connect, run the basics in order: laser on, emergency stop released, cable seated at both ends (and a data cable, not a charge-only one), **other control software closed** (LaserGRBL or a manufacturer app holding the port is a classic), and the correct device and connection type selected. The full checklist is in [common LightBurn errors](../troubleshooting/common-lightburn-errors.md#cannot-connect-device-not-found).

## Step 4: Decide where the job lands (Start From) {#start-from}

This is the setting behind most “it burned in the wrong spot” posts. **Start From** in the Laser window has three options:

| Start From | Where the job runs | Good for |
| --- | --- | --- |
| **Absolute Coords** | Exactly where the artwork sits on the LightBurn grid, measured from the machine origin | Machines that home; jigs and repeat work laid out on the grid |
| **Current Position** | Relative to wherever the head is when you press Start | Jogging the head to a corner of a scrap piece and running from there |
| **User Origin** | Relative to an origin you set (Set Origin in the Move window, or the controller's origin button on many DSP machines) | Repeatable fixtures without re-homing |

The 9-dot **Job Origin** selector under Start From decides which corner, side, or center of the job sits at that point. It only matters for Current Position and User Origin — it's greyed out for Absolute Coords. Galvo machines don't show Start From at all; they always work in absolute coordinates.

![The LightBurn Laser window with labels on the Start, Pause, and Stop buttons, the two Frame buttons, the Start From dropdown set to Absolute Coords, the 9-dot Job Origin selector, and the Devices button next to the device name Shop CO2](../assets/lightburn-basics/lightburn-laser-window.webp){ loading=lazy }

*The Laser window: Start From and Job Origin decide where the job lands.*

**Beginner rule:** pick one mode and stick with it until framing feels boring. If your machine homes, Absolute Coords is the most predictable. If it doesn't have homing switches, Current Position with a known Job Origin is the simpler habit.

## Step 5: Your first job (scrap)

1. Create a new file; confirm units (mm vs inches).
2. Draw a 20–50 mm square and a short line of text.
3. Assign the square to a **cut** or **engrave** layer intentionally — beginners often leave everything on the same layer.
4. Double-click the layer to open the **Cut Settings Editor**: set a conservative engrave first (you can cut after you trust focus).
5. Place the artwork where you want it relative to your chosen **Start From** mode (see Step 4).
6. Focus for material thickness ([focus and alignment](../machines/focus-and-alignment.md)).
7. Put scrap down; close interlocks; start exhaust.
8. **Frame** the job; adjust placement until the frame sits on the scrap.
9. Check **Preview** once — it catches surprises like a stray object or an unexpected travel path.
10. Run the job while watching through a safe viewing method for your machine class.
11. Stop immediately if you see uncontrolled flame.

Congratulations — that scrap is more valuable than a perfect Instagram post.

## Step 6: Frame before you burn {#frame}

The Laser window has two Frame buttons:

- **Bounding Box Frame** traces a rectangle around everything you're sending.
- **Rubber Band Frame** traces the tightest outline around the artwork, which is handier for odd shapes like a long diagonal or a triangle.

![Two close-ups of the LightBurn Laser window showing the Bounding Box Frame button (square icon) and the Rubber Band Frame button (dashed circle icon), each with its tooltip and keyboard shortcut](../assets/lightburn-basics/lightburn-frame-buttons.webp){ loading=lazy }

*The two Frame buttons. Hover over one to see what it does.*

Use Frame with the lid behavior your machine expects, with the beam off or at tracing power only — know which framing mode you are using.

**If the frame runs off the bed** or LightBurn warns the job is outside the work area, the usual causes are artwork placed outside the grey machine area, a work area in device settings that doesn't match the real bed, Current Position with art that extends past the head's travel, or rotary left enabled. Fixes are in [job outside the frame](../troubleshooting/common-lightburn-errors.md#job-outside-the-frame-outside-the-bed).

**If the frame looks right but the burn lands elsewhere**, your red dot and the beam aren't on the same spot. Never assume the red-dot preview equals the CO₂/diode beam path until you have verified offset calibration for your head. LightBurn has a **Laser Offset** setting in Device Settings for shifting output to match a red-dot pointer; follow your manufacturer's procedure too.

<div class="bb-cta bb-cta--mid" markdown="1">
**Want this to click faster?** [Master LightBurn](https://course.beardedbuildsco.com/master-lightburn?utm_source=wiki&utm_medium=cta&utm_campaign=lightburn-basics) walks the tools and workflows step by step — lifetime access, one clear path.
</div>

## Stop guessing settings {#stop-guessing-settings}

The most expensive LightBurn habit is guessing: run a job, it's too light, bump the power, run it again, scorch it. A settings chart from someone else's machine is a starting point at best.

1. Start from your manufacturer's suggested parameters if they publish them.
2. Run LightBurn's **Material Test** (Laser Tools menu) on scrap from the same batch you'll sell. Vary speed against power first.
3. Pick the best square, then test one other variable at a time (interval, passes).
4. Save the winner in the **Library** window with **Create new from layer**, named so future you knows what it is: `Birch 3mm cut — Shop CO₂ — 2in lens`.

![The LightBurn Material Test Generator dialog with labels on the Rows setting (Speed), the Columns setting (Power), the Preview, Frame, and Start buttons, the Edit Material Setting button, and the Output Size line](../assets/lightburn-basics/lightburn-material-test.webp){ loading=lazy }

*Material Test: rows vary speed, columns vary power.*

![The LightBurn Material Library window with labels on Select Library, Assign, Create new from layer, and Manage Library](../assets/lightburn-basics/lightburn-material-library.webp){ loading=lazy }

*The Material Library window: save the winning settings with Create new from layer.*

The full method is in [finding your settings](../materials/starter-settings.md). OneLaser owners can also load a compiled starter library from [OneLaser material libraries](material-libraries.md), then test those entries on scrap.

## Layers worth understanding early

LightBurn has four layer modes:

| Layer mode | Use |
| --- | --- |
| Line | Cuts or scores along paths |
| Fill | Engraves filled shapes / text |
| Offset Fill | Fills by following the outline inward — situational, learn after Line and Fill |
| Image | Photos and greyscale bitmaps |

![The LightBurn Cut Settings Editor for layer 00 with labels on the Output switch, the Speed and Max Power fields, the open Mode dropdown listing Line, Fill, and Offset Fill, and the OK button](../assets/lightburn-basics/lightburn-cut-settings-editor.webp){ loading=lazy }

*The Cut Settings Editor (double-click a layer to open it), with the Mode dropdown open.*

Name layers by process (`engrave`, `score`, `cut`) so files stay maintainable when you add operations.

### Cut order: engrave first, cut last {#cut-order}

By default LightBurn runs layers in the order they're listed in the Cuts / Layers window, top to bottom. Drag your engrave layers above your cut layers so a part doesn't drop or shift before its engraving is done.

For inner holes, the **Optimization Settings** button in the Laser window has a **Cut inner shapes first** option (the outer shape has to be closed for it to work). After changing anything there, check **Preview** to see the actual path and the time estimate.

## Artwork: SVGs, logos, text, and photos {#artwork}

- **Prefer vector** logos (SVG, DXF, AI, PDF) for clean cuts.
- **SVG with extra lines?** Artwork built by stacking shapes or using masks looks fine in a design program but shows up in LightBurn with every hidden path. Clean up the paths, or export as a PNG and engrave it as an image, or trace it.
- **After any import,** check the Cuts / Layers window. Make sure every object is on the layer you meant before you frame.
- **Logo only as a JPG or PNG?** **Trace Image** (Tools menu) turns high-contrast images like logos, silhouettes, and handwriting into vectors you can cut. Photos trace poorly.
- **Text:** **Convert to Path** (Edit menu) turns text into shapes. Do it before sending files to other shops if fonts might be missing.
- **Photos:** put them on an **Image** layer and choose an image mode. LightBurn's docs describe **Jarvis** as generally the best choice for photos, with **Stucki** close behind and slightly faster. Run a small photo test on scrap first — see [engraving slate](../materials/engraving-slate.md) for a real example.
- Keep strokes set appropriately for your import; hairline meanings differ by file type.
- Nest multiple parts with spacing for kerf and handling.

## Switching from LaserGRBL {#from-lasergrbl}

A lot of diode owners start in LaserGRBL and move to LightBurn. Three things trip people up, all covered in LightBurn's GRBL troubleshooting docs:

- **Speed units.** Many diode settings are published in **mm/min**. If LightBurn is set to mm/sec, the same number means a speed 60× faster, the machine never reaches it, and you get a weak burn. Check the speed units LightBurn is using for your device (Device Settings → Dimensions / Units) and convert old settings carefully.
- **S-value max.** LightBurn's **S-value max** in Device Settings has to match the `$30` (max spindle speed) value in your controller's firmware. Newer GRBL usually uses 1000, older versions 255. If the controller expects 1000 and LightBurn sends 255, you get roughly a quarter of the power. Type `$$` in the Console window to see `$30`.
- **Constant power.** LaserGRBL uses constant power mode (M3). If you want the same behavior, enable **Constant Power** in the Cut Settings Editor for that layer. Otherwise LightBurn uses variable power, which scales with the head's speed.

## Diode vs CO₂ in LightBurn

The workflow on this page is the same on both: device, Start From, layers, frame, test, save. The differences are in the machine, not the software.

- **Diode (mostly GRBL/GCode):** usually front-left origin, Console window available, and the LaserGRBL notes above apply. Some small diodes have no homing switches, so Current Position is the common habit.
- **CO₂ (often DSP controllers like Ruida):** usually homes to a rear corner on power-up, often has an origin button on the panel for User Origin, and if your head uses a red-dot pointer, check its offset before trusting it for placement.
- **Galvo machines:** common on fiber and UV. They don't show Start From or Job Origin; jobs always run in absolute coordinates inside the galvo field.

Choosing between them is a materials question — see [laser types](../machines/laser-types.md).

## After the first job

- Build a labeled test grid on your main materials
- Learn **User Origin** for repeatable jigs
- Learn **rotary** setup only after flat work feels boring ([rotary engraving](../projects/rotary-engraving.md))
- Try a real project end to end: [engraving a plaque](../projects/engraving-a-plaque.md)
- Backup `.lbrn2` files and your Material Library with the rest of your shop backups

## Learn LightBurn on your own, or take a LightBurn course?

You can learn LightBurn for free. This wiki and LightBurn's own documentation cover a lot, and if you run one machine and like reading docs, that may be all you need.

Where people get stuck is the order. Free videos jump around, and settings, origins, and layers all interact. That's why I built **Master LightBurn**: structured LightBurn training that walks the tools in the order you actually use them, from your first design to finished projects. It's $249 with lifetime access, including future updates, and a 30-day money-back guarantee if you've completed less than one-third of it.

## Related reading

- [Common LightBurn errors](../troubleshooting/common-lightburn-errors.md)
- [Finding your settings](../materials/starter-settings.md)
- [OneLaser LightBurn material libraries](material-libraries.md)
- [Engraving a plaque](../projects/engraving-a-plaque.md)
- [Rotary engraving](../projects/rotary-engraving.md)
- [Focus and alignment](../machines/focus-and-alignment.md)
- [Ventilation and safety](../machines/ventilation-and-safety.md)
- [Laser types: diode, CO₂, fiber, and UV](../machines/laser-types.md)
- [LightBurn's official documentation](https://docs.lightburnsoftware.com/){: target="_blank" rel="noopener" }

## Go further

<div class="bb-cta" markdown="1">
<p class="bb-cta__eyebrow">Primary next step</p>

### Master LightBurn

Structured LightBurn training from Bearded Builds — skip the scattered YouTube rabbit holes. Lifetime access with updates.

[**View the course →**](https://course.beardedbuildsco.com/master-lightburn?utm_source=wiki&utm_medium=cta&utm_campaign=lightburn-basics){: .bb-cta__btn }

Also: [Shop custom plaques](https://beardedbuildsco.com) · [YouTube](https://www.youtube.com/@BeardedBuildsCo) · [Course hub](https://course.beardedbuildsco.com?utm_source=wiki&utm_medium=cta&utm_campaign=lightburn-basics-hub)
</div>
