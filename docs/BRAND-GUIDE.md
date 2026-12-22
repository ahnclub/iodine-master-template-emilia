# Activation Products Website Brand Guide: Deep Winter

> **Updated Dec 22, 2026.** This replaces the Dec 21, 2026 version of this guide. What changed:
>
> | | Dec 21 (old) | Dec 22 (use this) |
> |---|---|---|
> | Logo | With "by Ian", 1200 x 249 | Without "by Ian", 2164 x 303 |
> | Small labels | Montserrat SemiBold 600, .3em | Montserrat Bold 700, 12px, .2em |
> | Body text | Work Sans Light 300 | Work Sans Regular 400 |
> | Card titles | Cormorant Garamond Light 300, 32–40px | Cormorant Garamond Regular 400, 32px |
> | Glass panel | See-through navy, `rgba(14,27,61,.58)` | #55626B to #2B5A50 to #0E1B3D, with a solid navy fallback |
> | The one italic word | Gold everywhere | Gold on dark, blue on light |
> | Page colors | About 60% dark and 40% light, led by navy | Light sections, full photos and the Instagram tones (see [Page tones](#page-tones)) |
> | Swipe cards | Not covered | A gradient on every card (see [Swipe cards](#swipe-cards)) |
> | Corners | 28px on panels and cards | 28px on large panels, 22px on cards |
>
> Copper is out. Anything the Dec 22 guide doesn't mention carries over from Dec 21.

**Follow this for all NEW website pages and landers, product templates, emails and shoppable product swipe cards.** Adopted Dec 21, 2026. Existing pages don't change unless the brand owner asks.

## Logo rule

> **Always use the real logo image. Never type the brand name in place of the logo.**

| Background | File |
|---|---|
| Light (Paper, Bone, white) | [`docs/logo/logo_ink.png`](logo/logo_ink.png) |
| Navy (Ink) | [`docs/logo/logo_bone.png`](logo/logo_bone.png) |

Both files are the new logo, without "by Ian" (Dec 22, 2026), 2164 x 303 with a transparent background. Never recolor or redraw them.

- `docs/` is never deployed, so copy the logo into the new page's own image folder. The `logo_ink.png` and `logo_bone.png` in `img/` are the old logo, used by the existing page. Don't use those on new work, and don't overwrite them.
- The left 4% of the image is empty. To line the logo up with the text below it, shift it left with `transform: translateX(-4%)`.

This covers every spot where a logo goes: headers, footers, emails, cards and graphics. Ordinary sentences can still use the name. Give the image the alt text "Activation" so screen readers, and emails with images turned off, still show it.

## Photo rule (for now, Dec 21, 2026)

> **Only use photos from the approved set. Use a placeholder for anything else. Don't generate new AI product photos or use stock product photos.**

These 68 files (64 photos, 4 logos and icons) are the whole approved set as of Dec 22, 2026, including 10 photos added that day and 2 Solaris photos with a corrected label. The label words on 23 more of them were corrected Dec 22, 2026 (marked ‡). Anything not listed needs a labeled placeholder on new work, including other photos already in this repo. If this section and section 07 of the guide differ, follow this section.

The photo files are not stored in this repo. Two are already here as smaller crops under other names, and are fine to use: `img/iodine_rocks.jpg` (from `split_iodine.jpg`) and `img/iodine_forest.jpg` (from `hero_activation.jpg` before its label was corrected, so its small gold seal still has the old wording). The two current Activation logos are in `docs/logo/`. For any other photo, ask the brand owner for the file, giving the description and size below, and use a labeled placeholder until you have it.

**Where a larger version exists, ask for that one** and crop from it.

### Approved photos by product

**Perfect Iodine**

| File | Shows | Pixels | Larger version |
|---|---|---|---|
| (ask the brand owner) | Perfect Iodine 500 mL on dark rocks | 1752 x 2336 |  |
| `split_iodine.jpg` | Perfect Iodine 500 mL | 1600 x 2000 | Yes, 1752 x 2336 |
| `perfect_elements.jpg` | Perfect Iodine 500 mL | 1600 x 1360 | Yes, 1752 x 2336 |
| `orbit_iodine.jpg` | Perfect Iodine 500 mL | 900 x 900 | Yes, 1752 x 2336 |
| `iodine_crystals_card.jpg` | Perfect Iodine 500 mL | 1400 x 1190 |  |
| `iodine_crystals_portrait.jpg` | Perfect Iodine 500 mL | 1200 x 1500 |  |
| `cs_iodine_crystals_card.png` | Perfect Iodine 125 mL, Canadian label (cut-out, small images only) | 304 x 304 |  |
| `detox_ian_factory.jpg` | Ian Clark with Perfect Iodine 500 mL and two small dropper bottles (not confirmed which product) | 2400 x 1335 |  |

**Black Cumin Seed Oil**

| File | Shows | Pixels | Larger version |
|---|---|---|---|
| (ask the brand owner) | Black Cumin Seed Oil on driftwood, amber background ‡ | 1752 x 2336 |  |
| `card_blackcumin.jpg` | Black Cumin Seed Oil ‡ | 1600 x 1360 | Yes, 1752 x 2336 |
| (ask the brand owner) | Black Cumin Seed Oil with red leaf and flowers ‡ | 1817 x 2272 |  |
| `perfect_press.jpg` | Black Cumin Seed Oil ‡ | 900 x 765 | Yes, 1817 x 2272 |
| (ask the brand owner) | Black Cumin Seed Oil with poppy heads, black background ‡ | 1695 x 2398 |  |
| `cs_card_blackcumin.png` | Black Cumin Seed Oil (cut-out, small images only) | 304 x 304 |  |

**Group shots**

| File | Shows | Pixels | Larger version |
|---|---|---|---|
| (ask the brand owner) | Perfect Iodine 500 mL and Black Cumin Seed Oil by a forest stream ‡ | 3004 x 1344 |  |
| `hero_activation.jpg` | Perfect Iodine 500 mL and Black Cumin Seed Oil ‡ | 2400 x 1074 | Yes, 3004 x 1344 |
| (ask the brand owner) | Black Cumin Seed Oil, Five Seed Blend and Styrian Pumpkin Oil | 2720 x 1530 |  |
| `pract_press.jpg` | Black Cumin Seed Oil, Five Seed Blend and Styrian Pumpkin Oil | 2000 x 1125 | Yes, 2720 x 1530 |

**Five Seed Blend**

| File | Shows | Pixels | Larger version |
|---|---|---|---|
| (ask the brand owner) | Five Seed Blend, two bottles, teal background ‡ | 2494 x 1664 |  |
| `hero_fiveseed.jpg` | Five Seed Blend ‡ | 1600 x 1067 | Yes, 2494 x 1664 |

**Coriander Seed Oil**

| File | Shows | Pixels | Larger version |
|---|---|---|---|
| `strip_press.jpg` | Coriander Seed Oil, Perfect Press ‡ | 895 x 597 | Yes, 895 x 1120 |
| `activation-coriander-green-grasses.jpg` | Coriander Seed Oil lying in green grasses, black background | 831 x 1248 |  |
| `activation-coriander-mossy-rock-leaf.jpg` | Coriander Seed Oil on mossy rock with a big leaf, brown background | 1024 x 1024 |  |
| `activation-coriander-balancing-rock-seeds.jpg` | Coriander Seed Oil on a balancing rock with coriander plant and seeds, tan background (small images only) ‡ | 895 x 1120 |  |

**Solaris**

| File | Shows | Pixels | Larger version |
|---|---|---|---|
| `activation-solaris-corrected-card.jpg` | Solaris 15 mL on wood, orange background, corrected label | 1600 x 1360 |  |
| `activation-solaris-corrected-square.jpg` | Solaris 15 mL on wood, orange background, square, corrected label | 1200 x 1200 |  |
| `card_solaris.jpg` | Solaris, old label with wrong words. **Use the corrected version** | 1600 x 1360 | `activation-solaris-corrected-card.jpg` (same size) |
| `orbit_solaris.jpg` | Solaris, old label with wrong words. **Use the corrected version** | 1200 x 1200 | `activation-solaris-corrected-square.jpg` (same size) |
| `cs_card_solaris.png` | Solaris (cut-out, small images only) | 228 x 228 |  |

**Ease Magnesium**

| File | Shows | Pixels | Larger version |
|---|---|---|---|
| `card_ease.jpg` | Ease Magnesium | 1600 x 1359 |  |
| `orbit_ease.jpg` | Ease Magnesium | 1200 x 1200 |  |
| `cs_card_ease.png` | Ease Magnesium (cut-out, small images only) | 228 x 228 |  |

**Restore**

| File | Shows | Pixels | Larger version |
|---|---|---|---|
| (ask the brand owner) | Restore on stone, green background ‡ | 1664 x 2480 |  |
| `card_restore.jpg` | Restore ‡ | 1498 x 1273 | Yes, 1664 x 2480 |
| `orbit_restore.jpg` | Restore ‡ | 1200 x 1200 | Yes, 1664 x 2480 |
| `oceans_alive.jpg` | **Shows Restore**, not Oceans Alive, despite the file name ‡ | 900 x 765 | Yes, 1664 x 2480 |
| `cs_card_restore.png` | Restore (cut-out, small images only) | 228 x 228 |  |

**Oceans Alive RECHARGE**

| File | Shows | Pixels | Larger version |
|---|---|---|---|
| (ask the brand owner) | Oceans Alive RECHARGE on wood with sea salt, light background ‡ | 1662 x 2496 |  |
| `oceans_recharge.jpg` | Oceans Alive RECHARGE ‡ | 1600 x 1360 | Yes, 1662 x 2496 |
| (ask the brand owner) | Oceans Alive RECHARGE, underwater scene ‡ | 1662 x 2496 |  |
| (ask the brand owner) | Oceans Alive RECHARGE on tree bark, green background | 1814 x 2272 |  |
| `cs_oceans_recharge.png` | Oceans Alive RECHARGE (cut-out, small images only) | 304 x 304 |  |
| `activation-recharge-ocean-rocks.jpg` | Oceans Alive RECHARGE on ocean rocks (small images only) ‡ | 832 x 1243 |  |

**Perfect K2D3**

| File | Shows | Pixels | Larger version |
|---|---|---|---|
| (ask the brand owner) | Perfect K2D3 on moss and stones, black background ‡ | 1752 x 2336 |  |
| `rail_k2d3.jpg` | Perfect K2D3 ‡ | 1200 x 450 | Yes, 1752 x 2336 |
| `activation-k2d3-bare-branch-jungle.jpg` | Perfect K2D3 on a bare branch, green jungle | 887 x 1152 |  |
| `activation-k2d3-mossy-log-forest.jpg` | Perfect K2D3 on a mossy log, sunny forest (small images only) | 1024 x 1024 |  |

**Perfect Immune**

| File | Shows | Pixels | Larger version |
|---|---|---|---|
| `Perfect-Immune.png` | Perfect Immune with plant, brown background | 1121 x 1403 |  |
| `perfect_immune_rail.jpg` | Perfect Immune | 1121 x 590 | Yes, 1121 x 1403 |
| `strip_bundles.jpg` | Perfect Immune | 894 x 596 | Yes, 1121 x 1403 |
| `activation-immune-curved-branch.jpg` | Perfect Immune with plant, lighter brown background (small images only) | 894 x 1120 | Yes, 1121 x 1403 |

**Perfect Nasal**

| File | Shows | Pixels | Larger version |
|---|---|---|---|
| `activation-nasal-grapefruit-calla-lily.jpg` | Perfect Nasal on soil with grapefruit and calla lily, light background | 895 x 1120 |  |

**Milk Thistle Oil**

| File | Shows | Pixels | Larger version |
|---|---|---|---|
| `activation-milk-thistle-purple-heather.jpg` | Milk Thistle Oil lying in purple heather, Canadian label (small images only) ‡ | 831 x 1248 |  |
| `activation-milk-thistle-moss-red-flowers.jpg` | Milk Thistle Oil on moss with dried red flowers, olive background, Canadian label (small images only) ‡ | 864 x 1159 |  |

**Symptom Tracker and courses**

| File | Shows | Pixels | Larger version |
|---|---|---|---|
| `split_tracker.jpg` | Symptom Tracker app on phone | 1020 x 1542 |  |
| `strip_courses.jpg` | Symptom Tracker app on phone | 1020 x 680 |  |

**Ian Clark**

| File | Shows | Pixels | Larger version |
|---|---|---|---|
| `ian_outdoor.jpg` | Portrait of Ian Clark | 1080 x 1350 |  |

**Scenes and backgrounds (no product)**

| File | Shows | Pixels | Larger version |
|---|---|---|---|
| `life_forest.jpg` | Forest stream | 1536 x 1024 |  |
| `life_micro.jpg` | Microscopic cells | 1536 x 1024 |  |
| `life_founder_lab.jpg` | Herbal lab bench, unbranded bottles | 1200 x 800 |  |
| `life_morning.jpg` | Man drinking water | 800 x 1200 |  |
| `community_blur.jpg` | People, blurred | 736 x 1104 |  |
| `footer_florals.jpg` | Dark florals | 736 x 1098 |  |
| `particle_sphere_poster.jpg` | Particle sphere graphic | 600 x 600 |  |

**Logos and icons**

| File | Shows | Pixels | Larger version |
|---|---|---|---|
| `logo_ink.png` | Activation logo without "by Ian", navy | 2164 x 303 |  |
| `logo_bone.png` | Activation logo without "by Ian", bone | 2164 x 303 |  |
| `a_drop.png` | Logo mark | 240 x 240 |  |
| `favicon.png` | Site icon | 64 x 64 |  |

‡ Label words corrected Dec 22, 2026. The picture, file name and pixel size are the same as before. Use the corrected version.

**Watch out for**

- `hero_forest.jpg` is not on the usable list. It shows a different brand's bottle, waiting for the owner's confirmation. Don't use it.
- `oceans_alive.jpg` shows Restore. For Oceans Alive, use the photos listed under Oceans Alive RECHARGE.
- The six `cs_` cut-outs are only 228 or 304 pixels wide. Use them for menu tiles and small marks, never for a large image.
- Never show a photo larger than its pixel size.

### Live products with no approved photo: use a placeholder

Checked against the live shop on Dec 21, 2026, and updated for the photos added Dec 22 (11 of 26 products):

- Perfect Uric
- Perfect K2 MK-7
- Perfect Bliss
- Amaranth
- Black Sesame
- Fifth Element Salt
- Ease Deep Soak
- The Activator
- Perfect Longevity Bundle
- Perfect Detox Bundle
- Perfect Oral Health Bundle

Covered, but only partly:

- **Styrian Pumpkin Oil:** only in a group shot with two other oils (`pract_press.jpg` or its larger version).
- **Perfect Iodine 125 mL:** only one 304-pixel cut-out, with the Canadian label.
- **Perfect Iodine Kit:** only the 500 mL bottle. There is no photo of the full kit.
- **Milk Thistle:** both photos show the Canadian label. The label words were corrected Dec 22, 2026. Still open: whether the Canadian label is OK to use.
- **Solaris 10 mL:** the corrected photos show the 15 mL label. There is no photo of the 10 mL label.

## Before you start

- This guide wins over the pages in this repo. Its Dec 22 values were measured from the live Deep Winter page. The existing pages here use an earlier look (Newsreader, Inter Tight and JetBrains Mono), so don't copy their fonts or colors into new work.
- `docs/` is reference only. It is listed in `.vercelignore`; never include it in a deployment.
- Sections 01 to 08 are the Dec 21 guide's words with the Dec 22 values put in, and the glass values written out as CSS, apart from a few lines in section 07 that are left out. Section 09 is from the Dec 22 guide. "Builder notes" at the end were added for this copy and are not part of the guide.

---

## Masthead

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/logo_bone.png">
  <img src="logo/logo_ink.png" alt="Activation" width="300">
</picture>

Website Brand Guide

Deep Winter, *applied.*

Deep navy, soft green, ocean teal, cream and a touch of gold. Thin, elegant headlines over dark, moody bottle photos. Use it to make every other page on activationproducts.com look like it belongs to the same company.

- VOL. 02 · DEEP WINTER
- SOURCE: THE LIVE DEEP WINTER PAGE, MEASURED 22 DEC 2026
- PARENT: DEEP WINTER BRAND MANUAL (OCT 2026)

## 01 · Colour

### Light sections, full photos and the Instagram tones.

New pages mix light sections, full photos and the Instagram tones. Navy is one color in the mix, never the only one. Don't put two dark sections back to back. Gold is for the one italic word on dark (#A99F7B on navy, #DCD4B8 on green or teal); Miron blue is for links, numbers, small marks and the italic word on light. The muted naturals are for section dots and tints, never for large areas.

| Name | Hex | Use |
|---|---|---|
| Ink | #0E1B3D | Navy. Text, headlines and buttons. Also one of the page tones below. |
| Ink 2 | #14244F | Card navy. Behind older product cards. New ones use the page tones below. |
| Paper | #FBF9F5 | Default page background. |
| Bone | #F2EEE6 | Text and buttons on navy. Also a second light background. |
| Cool Gold | #A99F7B | The one italic word on navy, plus tiny numbers. Never words on light. |
| Light Gold | #DCD4B8 | Small gold words on green or teal. |
| Miron Blue | #1F2F7A | Links, numbers, small accents, and the italic word on light. |
| Sage | #8FA58B | Category dot · Perfect Elements. |
| Sea | #7FA7B5 | Category dot · Perfect Press oils. |
| Slate | #5B7896 | Category dot · bundles. |
| Clay | #B98A7E | Category dot · courses. |
| Stone | #D9D3C7 | Hairlines, dividers, quiet fills. |
| Muted | #5E5D58 | Secondary copy and captions on light. |
| Glass grey | #55626B | Where the glass panels start. |
| Glass green | #2B5A50 | The middle of the glass panels, before they fade to navy. |

### Page tones

The Instagram tones, and where each one goes on a page.

| Tone | Value | Where |
|---|---|---|
| Green blend | `linear-gradient(135deg,#55626B 0%,#2B5A50 52%,#0E1B3D 100%)` | Top strip, cart bar, "What is inside", a product card |
| Ocean teal | `linear-gradient(145deg,#15686B 0%,#0D4B51 46%,#052329 100%)` | A product card, footer |
| Navy-teal | `linear-gradient(160deg,#0E1B3D,#123232)` | A product card, phone menu |
| Navy (Ink) | `#0E1B3D` | Compare table with a cream column. Glass card on the forest guarantee |
| Golden sand | `linear-gradient(155deg,#F7EFDD 0%,#EBDCB9 70%,#CDB67F 125%)` | Reviews |
| Mist | `linear-gradient(160deg,#EEF0EC,#E4E9E5)` | Trust row, questions |
| Cream (Bone) | `#F2EEE6` | Research |
| Warm white (Paper) | `#FBF9F5` | The founder's words, and the background behind the product cards |
| Clear forest photo | The photo, with a light card on top | Buy box |

**Small gold words:** #DCD4B8 on green or teal, #A99F7B on navy.

**No copper.** It was in an older palette (#B8673A). Use Miron blue instead.

## 02 · Type

### Three faces, one job each.

Cormorant Garamond says it. Montserrat labels it. Work Sans explains it. A page that mixes these jobs stops looking like Activation.

- **Cormorant Garamond · Light 300 for statements, Regular 400 for card titles · line-height .95–1.1 · letter-spacing −.01em on statements**
  - Sample: The protocol, *perfected.*
  - Rule: One word per statement goes italic, never two, never a whole phrase. Gold on navy, light gold (#DCD4B8) on green or teal, Miron blue on light. Hero 52px on a phone and 95px on a computer. Section heads 34–42px on a phone and up to 78px on a computer. Card titles 32px. Keep headlines thin and short, never heavy or bold.
- **Montserrat · Bold 700 for labels and eyebrows, SemiBold 600 for buttons**
  - Sample: Ian's Core Six · Formulated by Ian Clark · Shop all products
  - Rule: Always uppercase. Tracking .2em for labels, eyebrows and kickers, .16em for buttons, .18em for pills. 12px. Never used for sentences.
- **Work Sans · Regular 400 for body, captions and data, Medium 500 for bold**
  - Sample: Since 2007, Ian Clark's family-owned company has made raw, clean supplements in-house in Ontario, Canada. Body copy runs 15–17px at 1.55–1.6 line-height, 60–70 characters a line, in Ink on Paper or Bone at 86% on dark.
  - Rule: Medium 500 for bold inside body, nav links and prices. Numbers use lining figures.

## 03 · Glass

### Everything that floats is *glass.*

Two recipes only: the glass panel, and a light glaze over Paper. The panel is grey-green fading into navy, with a soft shine in the top corner. Both carry the same diagonal sheen, a 1px light edge and a long soft shadow. Copy these values rather than inventing a new blur.

**Glass panel**

```css
background-color: #0E1B3D; /* navy fallback where gradients don't show */
background-image:
  linear-gradient(135deg, rgba(255,255,255,.24) 0%, rgba(255,255,255,.08) 28%, rgba(255,255,255,0) 52%), /* sheen */
  linear-gradient(135deg, #55626B 0%, #2B5A50 52%, #0E1B3D 100%);
color: #F2EEE6;
border: 1px solid rgba(255,255,255,.20);
box-shadow: inset 0 1px 0 rgba(255,255,255,.30), 0 24px 60px -24px rgba(9,17,40,.55);
```

**Light glaze** (used by the scrolled header only)

```css
background: linear-gradient(135deg, rgba(255,255,255,.72), rgba(236,240,238,.55));
backdrop-filter: blur(22px) saturate(170%);
```

**Sheen (both)**, the `--gl-sheen` value

```css
linear-gradient(135deg, rgba(255,255,255,.24) 0%, rgba(255,255,255,.08) 28%, rgba(255,255,255,0) 52%)
```

Radii: 28px for large panels, 22px for cards, 20–22px for rows and tiles, 18px for small chips, 999px for buttons.

## 04 · Buttons

### Three buttons. No fourth.

Montserrat SemiBold 12px, .16em tracking, uppercase, 50px tall (42px in the nav), full pill. They lift 2px on hover and the arrow slides 4px. Never pulse a CTA.

Samples shown: "Find your protocol →" (Bone fill), "Shop all products" (glass outline), "Primary on dark" (Bone fill).

Bone fill = the one action we want, on dark. Glass outline = the alternative, on dark. Ink fill with Bone letters = the primary on light sections. Always a full pill, never square. One bone button per view.

## 05 · Components

### The pieces the homepage is made of.

Reuse these shapes on the rest of the site before designing anything new.

- **Core Six product card**: Photo on top, its own image blurred 40px behind the card as a colour glow, glass text panel below.
  - Pill "CORE SIX 01" + category dot
  - Serif title 32px Regular 400, body at 86% opacity
  - Words big enough to read on a phone
  - Price as a Work Sans label, Shop button
  - Bestseller emblem top-left, 92px
- **List card**: Paper background, 22px corners, thin Stone lines between rows, Miron blue "See more" link at the bottom. For a collection and its prices.
- **Bestseller emblem**: Two hairline rings, caps running the band, the A-drop at centre on Miron ground.
  - Only on the six Core Six cards
  - Never on a bundle or a course
- **Shop menu panel**: 420px glass panel, 76px frosted tiles, one row per product, "Shop All Products" closing the panel.
  - Opens on hover, Esc closes it
  - Repeats inside the mobile drawer
- **Eyebrow + statement**: Every section opens with a Montserrat eyebrow, then one serif statement with a single italic word (gold on dark, blue on light).
  - Eyebrow 12px, Bold 700, .2em tracking
  - Never two statements in a row
- **Section rhythm**: 1320px container, 32px gutters, 76px vertical padding, hairline rule between sections.
  - Full-bleed photo bands break the rhythm on purpose, once or twice a page
- **Motion**: Reveals rise 105% behind a mask over 1s; everything else moves in .3–.5s on cubic-bezier(.7,0,.2,1).
  - Hero background parallax .18
  - No bounce, no pulse, no autoplay carousels

### Swipe cards

The picture cards shoppers swipe at the top of a product page. Every new card sits on a gradient you can clearly see at phone size.

| Card | Tone | Value | Words |
|---|---|---|---|
| First card | The Instagram green blend | `linear-gradient(135deg,#55626B 0%,#2B5A50 52%,#0E1B3D 100%)` | Bone |
| Benefits | Mist into soft green | `linear-gradient(160deg,#EEF0EC 0%,#E4E9E5 20%,#A9BCA6 90%)` | Ink |
| Ingredients | Golden sand | `linear-gradient(155deg,#F7EFDD 0%,#EBDCB9 42%,#C2AB6E 100%)` | Ink |
| Compare | The green blend again | `linear-gradient(200deg,#55626B 0%,#2B5A50 52%,#0E1B3D 100%)` | Bone |
| Review | Navy into teal | `linear-gradient(165deg,#0E1B3D 0%,#0D4B51 60%,#15686B 100%)` | Bone |
| Price | Sand into pale blue | `linear-gradient(195deg,#EBDCB9 0%,#F2EEE6 32%,#C3D3D6 68%,#9FB3B7 100%)` | Ink |
| Second ingredient tile | Ocean teal | `linear-gradient(145deg,#15686B 0%,#0D4B51 46%,#052329 100%)` | Bone |
| Price box | Green blend | `linear-gradient(110deg,#55626B 0%,#2B5A50 52%,#0E1B3D 100%)` | Bone |
| Glass panel, light cards | See-through white | `linear-gradient(145deg,rgba(255,255,255,.86),rgba(255,255,255,.30))` | Ink |
| Glass panel, dark cards | See-through navy | `linear-gradient(150deg,rgba(14,27,61,.12),rgba(14,27,61,.50))` | Bone |

- No flat backgrounds, and never a whole set in navy.
- The Instagram green blend leads: the first card, the compare card and the price box.
- Panels are glass or soft gradients.
- Small gold words, and the italic word on dark cards, are soft gold: #DCD4B8. No copper.
- Large type that reads on a phone. Same card layouts as before.
- Saved cards stay as they are.
- On light cards the italic word is Miron blue, and small print is #24313A.
- A second review card uses the green blend at 160deg. A third uses Ocean teal at 215deg.
- The shopper swipes by hand. No autoplay.
- The Bestseller emblem goes only on the six Core Six products, never on a bundle or a course.

## 06 · The shop menu, in place

### How a panel sits on a photo.

- Panel heading: Ian's Core Six
- Menu row: Core Six 01 / Black Cumin Seed Oil / 250 mL · $49
- Menu row: Core Six 02 / Perfect Iodine / 2 sizes · from $39
- Menu row: Core Six 03 / Solaris / 2 sizes · from $39

| Token | Value | Where |
|---|---|---|
| `--gl-sheen` | `135° white .24 → 0` | Every glass surface |
| `--gl-dark` | `135° #55626B → #2B5A50 52% → #0E1B3D` | Glass panels, always over solid Ink |
| Panel width | `420px` | Shop menu |
| Tile | `76px · radius 18px` | Menu rows |
| Row gap | `18px` | Menu rows |
| Panel radius | `28px` | Large panels, hero glass |
| Card radius | `22px` | Product and list cards |

## 07 · Photography

### Cool light.

Dark, quiet and natural. The bottle is the star, with light from one side. Product photos are warm against deep cool surroundings; lifestyle is quiet, no faces competing with the bottle.

- Photo (Black Cumin Seed Oil on driftwood): Product hero: one bottle, one natural prop, amber-to-dark gradient behind.
- Photo (Restore on stone): Same framing across the six, so the card row reads as a set.
- Photo (Forest stream): Full-bleed scenes stay cool and dim enough for bone text at the left.
- Photo (Cut-out packshot): Cut-outs on transparent background for menu tiles and small marks.

**Do**
- Pull from the full-res library and crop; never upscale a web file
- Keep the bottle label readable at the size it will be seen
- Darken a scene with the gradient overlay, not by dimming the photo
- Shoot or pick cool surroundings: stone, water, snow, winter greenery

**Don't**
- No AI-generated or AI-composited product scenes
- No retouching outside Photoshop on a real packshot
- No stock photos of people holding other brands' bottles
- No warm orange grade; this brand is cool-lit

(The page ends this section with a note on where its photos are stored. That note is left out of this copy. Use the photo rule at the top.)

## 08 · Rolling it out

### How the rest of the site catches up.

Order matters: the pieces every page shares come first, so each later page inherits the look instead of being redesigned.

1. **Header, shop menu and footer**: One nav and one footer for every page. Do these first and every page moves at once.
2. **Type and colour tokens**: Swap the site's variables to the ones above, so headings, buttons and labels change everywhere without new layouts.
3. **Buy box and cart**: The glass panel, pill buttons and price labels. Highest-traffic surface after the homepage; keep every existing cart feature.
4. **Product pages**: Hero photo band, eyebrow + statement, Core Six card styling for related products.
5. **Shop All and collections**: Card grid reusing the Core Six card exactly, category dots for the four families.
6. **Learn, quizzes and account**: Last: these inherit nav, type and buttons, and only need their own section rhythm.

## 09 · In emails

### Same look, made simpler.

- Start and end on navy. Go light in the middle.
- One italic word: gold on navy, blue on light.
- Body text at least 16px. Labels at least 13px, a little bigger than on the site.
- Use a solid color where the site uses glass. Most inboxes can't show glass.
- Apple Mail and iPhone Mail usually show the real fonts. Gmail and most Outlook usually show a backup, so set Georgia for headlines and Arial for everything else. This hasn't been tested in real inboxes yet.

## Do and don't

**Do**
- Mix light sections, full photos and the Instagram tones
- Keep headlines thin and short
- Put one word in italics
- Keep product card words big enough to read on a phone
- Use photos from the approved set

**Don't**
- No all-navy pages
- No two dark sections back to back
- No copper
- No gold words on light backgrounds
- No heavy, bold headlines
- No square corners or square buttons
- No typed-out logo

## Footer

Measured from the live Deep Winter page on December 22, 2026. The shop, product and course pages still have the older look, so they aren't part of this guide. Product claims and the dietary-supplement disclaimer are unchanged by anything here.

---

## Starter CSS

Fonts:

```html
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;1,300;1,400&family=Montserrat:wght@400;500;600;700;800&family=Work+Sans:wght@300;400;500&display=swap" rel="stylesheet">
```

This is the Dec 21 guide page's stylesheet with the Dec 22 values put in and embedded photos replaced with `PHOTO`. The first block holds the design tokens. Class names such as `.glassdemo`, `.cmp` and `.sp-stage` belong to the guide page's own demos, so take the values and rename as needed.

```css
:root{--ink:#0E1B3D;--ink2:#14244F;--bone:#F2EEE6;--paper:#FBF9F5;--stone:#D9D3C7;--sage:#8FA58B;--sea:#7FA7B5;--slate:#5B7896;--clay:#B98A7E;--muted:#5E5D58;--gold:#A99F7B;--soft-gold:#DCD4B8;--miron:#1F2F7A;--glass-grey:#55626B;--glass-green:#2B5A50;
--green:linear-gradient(135deg,#55626B 0%,#2B5A50 52%,#0E1B3D 100%);--teal:linear-gradient(145deg,#15686B 0%,#0D4B51 46%,#052329 100%);--navy-teal:linear-gradient(160deg,#0E1B3D,#123232);
--sand:linear-gradient(155deg,#F7EFDD 0%,#EBDCB9 70%,#CDB67F 125%);--mist:linear-gradient(160deg,#EEF0EC,#E4E9E5);
--serif:"Cormorant Garamond",Georgia,serif;--sans:"Work Sans",Helvetica,Arial,sans-serif;--mono:"Montserrat",Helvetica,Arial,sans-serif;
--gl-sheen:linear-gradient(135deg,rgba(255,255,255,.24) 0%,rgba(255,255,255,.08) 28%,rgba(255,255,255,0) 52%);
--gl-dark:linear-gradient(135deg,#55626B 0%,#2B5A50 52%,#0E1B3D 100%);--gl-light:linear-gradient(135deg,rgba(255,255,255,.72),rgba(236,240,238,.55));
--gl-edge:rgba(255,255,255,.20);
--gl-shadow:inset 0 1px 0 rgba(255,255,255,.30),inset 0 0 0 1px rgba(255,255,255,.04),0 24px 60px -24px rgba(9,17,40,.55)}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{font-family:var(--sans);font-weight:400;color:var(--ink);background:var(--paper);-webkit-font-smoothing:antialiased}
img{display:block;max-width:100%}
a{color:inherit;text-decoration:none}
b,strong{font-weight:500}
.wrap{max-width:1320px;margin:0 auto;padding:0 32px}
.eyebrow{font-family:var(--mono);font-weight:700;font-size:12px;letter-spacing:.2em;text-transform:uppercase}
h1,h2,h3{font-family:var(--serif);font-weight:300;letter-spacing:-.01em}
h3{font-size:32px;font-weight:400;letter-spacing:0}
em{font-style:italic;color:var(--miron)}
.mast em{color:var(--gold)}.gl-dark em,.sp-panel em,footer em{color:var(--soft-gold)}
p{line-height:1.6}
.note{font-size:14.5px;color:var(--muted);line-height:1.65;max-width:62ch}
/* masthead */
.mast{position:relative;color:var(--bone);overflow:hidden;padding:86px 0 70px}
.mast .bg{position:absolute;inset:0;background:url(PHOTO) center/cover;transform:scale(1.06)}
.mast::after{content:"";position:absolute;inset:0;background:linear-gradient(90deg,rgba(9,17,40,.86) 0%,rgba(9,17,40,.55) 55%,rgba(9,17,40,.25) 100%)}
.mast .inner{position:relative;z-index:2}
.mast h1{font-size:clamp(52px,6.6vw,95px);line-height:.95;max-width:14ch;margin:18px 0 20px}
.mast p{max-width:54ch;font-size:17px;opacity:.9}
.mast .gl{display:inline-block;margin-top:26px;padding:14px 18px;border-radius:18px;font-family:var(--mono);font-size:11px;letter-spacing:.14em;line-height:2;
 background-color:var(--ink);background-image:var(--gl-sheen),var(--gl-dark);border:1px solid var(--gl-edge);box-shadow:var(--gl-shadow)}
/* sections */
section{padding:76px 0;border-top:1px solid rgba(14,27,61,.10)}
section>.wrap>.eyebrow{color:var(--miron);margin-bottom:12px}
section h2{font-size:clamp(34px,3.6vw,52px);margin-bottom:10px}
.lede{max-width:70ch;font-size:17px;color:var(--muted);margin-bottom:36px}
/* colour */
.sw{display:grid;grid-template-columns:repeat(auto-fill,minmax(188px,1fr));gap:18px}
.sw .c{border-radius:20px;overflow:hidden;border:1px solid rgba(14,27,61,.10);background:#fff}
.sw .chip{height:104px}
.sw .t{padding:12px 14px 14px}
.sw .t b{display:block;font-size:14.5px}
.sw .t span{display:block;font-family:var(--mono);font-size:10.5px;letter-spacing:.14em;color:var(--muted);margin-top:3px}
.sw .t small{display:block;font-size:12.5px;color:var(--muted);margin-top:7px;line-height:1.45}
/* type */
.type{display:grid;gap:22px}
.type .row{background:#fff;border:1px solid rgba(14,27,61,.10);border-radius:22px;padding:28px 30px}
.type .spec{font-family:var(--mono);font-weight:700;font-size:12px;letter-spacing:.2em;text-transform:uppercase;color:var(--miron);margin-bottom:14px}
.type .s1{font-family:var(--serif);font-weight:300;font-size:clamp(36px,4.4vw,64px);line-height:1}
.type .s2{font-family:var(--mono);font-weight:700;font-size:12px;letter-spacing:.2em;text-transform:uppercase}
.type .s3{font-size:17px;line-height:1.6;max-width:66ch}
.type .rule{margin-top:14px;font-size:13.5px;color:var(--muted);line-height:1.6}
/* glass demo */
.glassdemo{position:relative;border-radius:28px;overflow:hidden;padding:34px;background:url(PHOTO) center/cover}
.glassdemo .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:20px}
.gl-dark,.gl-light{border-radius:28px;padding:22px 24px}
.gl-dark{color:var(--bone);background-color:var(--ink);background-image:var(--gl-sheen),var(--gl-dark);border:1px solid var(--gl-edge);box-shadow:var(--gl-shadow)}
.gl-light{color:var(--ink);background:var(--gl-light);backdrop-filter:blur(22px) saturate(170%);border:1px solid rgba(255,255,255,.6);box-shadow:inset 0 -1px 0 rgba(255,255,255,.6),0 10px 30px -18px rgba(14,27,61,.35)}
.gl-dark b,.gl-light b{display:block;font-family:var(--mono);font-weight:700;font-size:12px;letter-spacing:.2em;text-transform:uppercase;margin-bottom:8px}
.gl-dark code,.gl-light code{font-family:var(--mono);font-size:11.5px;line-height:1.9;letter-spacing:.02em;opacity:.9}
/* buttons */
.btns{display:flex;gap:14px;flex-wrap:wrap;align-items:center;background:var(--ink);padding:28px;border-radius:24px}
.btn{display:inline-flex;align-items:center;gap:10px;height:50px;padding:0 26px;border-radius:999px;font-family:var(--mono);font-weight:600;font-size:12px;letter-spacing:.16em;text-transform:uppercase;transition:transform .3s}
.btn:hover{transform:translateY(-2px)}
.btn-bone{background:var(--bone);color:var(--ink)}
.btn-ink{background:var(--ink);color:var(--bone);border:1px solid rgba(242,238,230,.25)}
.btn-line{color:var(--bone);border:1px solid rgba(255,255,255,.38);background:linear-gradient(135deg,rgba(255,255,255,.22),rgba(255,255,255,.06));backdrop-filter:blur(12px) saturate(160%)}
/* component cards */
.cmp{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:22px}
.cmp .c{background:#fff;border:1px solid rgba(14,27,61,.10);border-radius:22px;padding:24px 26px}
.cmp .c h3{font-size:32px;margin-bottom:8px}
.cmp .c p{font-size:14.5px;color:var(--muted)}
.cmp .c ul{margin:12px 0 0 18px;font-size:14px;color:var(--muted);line-height:1.75}
/* shop panel demo */
.panelrow{display:grid;grid-template-columns:minmax(0,420px) 1fr;gap:34px;align-items:start}
.sp-stage{border-radius:28px;padding:30px;background:url(PHOTO) center/cover}
.sp-panel{width:100%;max-width:420px;padding:18px 18px 16px;border-radius:28px;color:#F7F7F9;background-color:var(--ink);background-image:var(--gl-sheen),var(--gl-dark);border:1px solid var(--gl-edge);box-shadow:inset 0 1px 0 rgba(255,255,255,.28),0 30px 70px -30px rgba(8,14,28,.75)}
.sp-head{font-family:var(--mono);font-weight:700;font-size:12px;letter-spacing:.2em;text-transform:uppercase;color:rgba(232,236,242,.8);padding:6px 8px 12px}
.sp-row{display:flex;align-items:center;gap:18px;padding:7px;border-radius:20px}
.sp-tile{flex:none;width:76px;height:76px;border-radius:18px;overflow:hidden;background:linear-gradient(160deg,rgba(255,255,255,.20) 0%,rgba(255,255,255,.08) 55%,rgba(255,255,255,.04) 100%),rgba(120,136,156,.22);border:1px solid rgba(255,255,255,.20);box-shadow:inset 0 1px 0 rgba(255,255,255,.28)}
.sp-tile img{width:100%;height:100%;object-fit:contain}
.sp-txt small{font-family:var(--mono);font-weight:700;font-size:12px;letter-spacing:.2em;text-transform:uppercase;color:rgba(232,236,242,.72)}
.sp-txt b{display:block;font-weight:500;font-size:18px;color:#fff;margin-top:3px}
.sp-txt i{font-style:normal;font-size:13.5px;color:rgba(232,236,242,.82)}
/* photography */
.shots{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px}
.shots figure{border-radius:20px;overflow:hidden;background:#fff;border:1px solid rgba(14,27,61,.10)}
.shots img{aspect-ratio:4/3.4;object-fit:cover;width:100%}
.shots figcaption{padding:12px 14px;font-size:13px;color:var(--muted);line-height:1.5}
.rules{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:18px;margin-top:26px}
.rules div{border-radius:20px;padding:20px 22px;border:1px solid rgba(14,27,61,.12)}
.rules .do{background:rgba(143,165,139,.12);border-color:rgba(143,165,139,.45)}
.rules .dont{background:rgba(185,138,126,.12);border-color:rgba(185,138,126,.45)}
.rules b{display:block;font-family:var(--mono);font-weight:700;font-size:12px;letter-spacing:.2em;text-transform:uppercase;margin-bottom:10px}
.rules ul{margin-left:17px;font-size:14.5px;line-height:1.8;color:var(--muted)}
/* tokens table */
table{width:100%;border-collapse:collapse;font-size:14.5px}
th,td{text-align:left;padding:12px 14px;border-bottom:1px solid rgba(14,27,61,.10);vertical-align:top}
th{font-family:var(--mono);font-weight:700;font-size:12px;letter-spacing:.2em;text-transform:uppercase;color:var(--miron)}
td code{font-family:var(--mono);font-size:12.5px;color:var(--ink)}
td:last-child{color:var(--muted)}
/* rollout */
.steps{counter-reset:s;display:grid;gap:14px}
.steps li{list-style:none;counter-increment:s;display:flex;gap:18px;background:#fff;border:1px solid rgba(14,27,61,.10);border-radius:20px;padding:20px 24px}
.steps li::before{content:counter(s,decimal-leading-zero);font-family:var(--mono);font-weight:600;font-size:12px;letter-spacing:.16em;color:var(--miron);padding-top:4px}
.steps b{display:block;font-size:17px;margin-bottom:4px}
.steps p{font-size:14.5px;color:var(--muted)}
footer{background:var(--teal);color:var(--bone);padding:54px 0 64px;margin-top:0}
footer .eyebrow{opacity:.65}
footer p{font-size:14.5px;opacity:.82;max-width:70ch;margin-top:12px}
@media (max-width:860px){
 .wrap{padding:0 20px}.panelrow{grid-template-columns:1fr}
 section{padding:54px 0}.mast{padding:64px 0 54px}
}
```

## Builder notes (not part of the guide)

**Where the guide disagrees with itself**

| Topic | What it says | Use |
|---|---|---|
| Prices | The Dec 21 guide called prices Montserrat labels in one place and Work Sans in two others | Work Sans Medium 500 |
| Glass on product cards | The Dec 22 guide draws the panel as a solid gradient, but says the live site's cards pick up the photo's colors | The glass panel recipe in section 03 |

The "Use" column is a working choice, not a brand ruling.

**Contrast (calculated)**

- Cool Gold on Ink is 6.4:1. On Paper it is only 2.5:1, so use Miron Blue there.
- On the green blend and the glass panel, use Light Gold #DCD4B8: 5.3:1 on the green, 4.2:1 on the grey. Keep small gold words off the grey corner. Cool Gold is only 3.0:1 on the green and 2.4:1 on the grey.
- On Ocean teal, Light Gold is 4.4:1 in the lightest corner and 6.6:1 or more past the middle.
- Bone on the glass panel is 6.8:1 on the green and 5.4:1 on the grey, and about 3:1 in the brightest top-left corner. Keep small text out of that corner.
- Miron Blue on Ink is 1.4:1, which is unreadable. Use Miron Blue on light backgrounds only (11.4:1 on Paper).
- Ink on Bone is 14.6:1 and Muted on Paper is 6.3:1.

**Not covered by the guide:** voice and tone, and claims rules (it only says product claims and the dietary-supplement disclaimer are unchanged). As a starting point:

- **Swipe cards:** follow "Swipe cards" in section 05.
- **Emails:** follow section 09. Put the logo image at the top, never the typed name, and use the same three button styles.
