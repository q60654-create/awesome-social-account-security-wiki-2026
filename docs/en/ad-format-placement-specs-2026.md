# Multi-Placement Ad Creative Sizes & Layout Guide 2026

> Part of the **Awesome Overseas Social Media Account Security & Risk Control Wiki 2026** — a de-commercialised technical troubleshooting wiki.

- **平台 / Platform:** 通用
- **主站原文 / Source (中文):** https://facai.lol/blog/ad-format-placement-specs-2026
- **Source (English):** https://facai.lol/blog/en/ad-format-placement-specs-2026
- **速查卡 / Cheat sheet (中文):** https://telegra.ph/多版位素材尺寸与安全区排障一稿多版实操指南-速查手册-12-15
- **Cheat sheet (English):** https://telegra.ph/Multi-Placement-Ad-Creative-Sizes--Layout-Guide-2026-Quick-Guide-12-15
- **另一种语言 / Other language:** [中文](../zh/ad-format-placement-specs-2026.md)

---

> **Key Takeaway:** Multi-placement delivery only performs when every placement gets a purpose-built aspect ratio, so build one master visual and derive 1:1, 4:5, and 9:16 versions from it rather than relying on automatic cropping. Specs are the most neglected stage of the creative pipeline, yet fixing them is the fastest route to stable click-through rates and healthier accounts.

## Why does multi-placement delivery break single-ratio creatives?

Multi-placement delivery is the default setup now: a single ad runs across feed, stories, reels, and search results simultaneously while the system allocates traffic automatically. The system decides where impressions go, but it cannot redesign your image. When a creative exists in only one aspect ratio, the selling point gets cropped in stories and the layout collapses in search placements, and click-through rate follows it down.

Specs look like a basic topic, yet this is the most neglected part of the creative pipeline and the one with the most immediate payoff once fixed. The failure is rarely a design failure in isolation; it is a coverage failure. A missing ratio means the system simply has nothing strong to serve in that slot, so the placement underperforms and the account absorbs the cost.

## What are the core placements and creative specs at a glance?

Each placement imposes its own geometry and its own overlap risks. The table below summarizes the requirements that matter most before upload.

| Placement | Recommended ratio | Master size guidance | Key risk to manage |

| --- | --- | --- | --- |

| Feed (mobile and desktop) | 1:1 square for adaptability; 4:5 vertical fills card height on desktop | 1080×1080 or higher | Platform re-compression blurring files that were not compressed first |

| Stories and reels | 9:16 full-screen vertical | 1080×1920 | Top status area and bottom interaction bar overlapping core messaging |

| Search results | Square or vertical only | Clean single-subject image | Copy truncation and busy collages turning to mush in a small card |

| Mixed placement groups | At least 1:1, 4:5, 9:16 | Derived from one master | Strong placements skipped because a ratio is missing |

For feed, output both the square and the 4:5 version, keep master images at 1080×1080 or higher, and compress files to the platform's recommended size before upload so the platform's own re-compression does not blur them. For stories and reels, start at 1080×1920 and treat the top status area and bottom interaction bar as frequent overlap zones. For search, front-load the core keyword in the headline and choose a clean single-subject image instead of a busy collage. For mixed placement groups, prepare at least three ratios — 1:1, 4:5, and 9:16 — because production cost is low while coverage stays complete.

## How do you run a one-master-many-versions workflow?

The workflow is deliberately sequential: lock the design language once, then re-compose rather than rescale. Follow these steps in order.

1. **Lock the master first**: build the primary visual at 4:5 on the artboard, fixing the relative positions of the headline, the product subject, and the call-to-action, and lock brand colors and typography at the same time.

2. **Derive the sizes**: export 1:1 and 9:16 from the master. The point is re-composition, not scaling — verticals should exploit the tall canvas with larger type and a wider hierarchy.

3. **Name systematically**: use a product_hook_ratio_language naming convention so files are recognizable inside the ads manager and in post-mortems without digging through notes.

4. **Layer the copy**: keep two to three alternates each for primary text, headline, and description to pair with creative combinations in later single-variable iterations.

Because the master fixes relative positions before any export, every derived version inherits the same hierarchy and the same brand cues. That consistency is what makes later single-variable testing meaningful: when only one element changes between iterations, the result tells you something.

## Where do safe zones and text legibility get violated?

Vertical placements are where safe zones get violated most. In stories, roughly the top strip sits under the profile and account name, and the bottom section carries the reply box and CTA — core messaging belongs in the middle band. Anything placed in those overlap zones can be covered regardless of how well it was designed.

In feed, legibility matters just as much. Primary text folds after a few lines, so the first line must carry the hook. Keep in-image text minimal and solve hierarchy with layout rather than stacking words. Use clear dark-on-light or light-on-dark contrast so the ad stays readable in night mode and under bright light.

Make per-placement previewing a habit before launch. It costs far less than fixing images afterward, and it catches the exact overlaps and truncations that a single-ratio export hides.

## Where does automatic adaptation end?

Automatic adaptation — cropping and ratio conversion — is an emergency fallback, not a production method. It crops around the geometric center, cannot tell where your selling-point text sits, and routinely cuts off key elements. Auto-generated template layouts also converge toward sameness, and homogeneous creatives drag CPM performance down.

The right positioning is simple: automatic adaptation as a safety net, human-derived versions as the workhorse. Before every new campaign goes live, step through the preview of each placement, confirm nothing is blocked or truncated, and only then scale delivery.

## Should creative specs be treated as the foundation of the delivery chain?

Yes. Creative specs are the foundation of the whole delivery chain. Build a master-derivation workflow by aspect ratio, respect safe zones, and treat automatic adaptation as backup only. Once that pipeline runs smoothly, placement coverage is complete, CTR stabilizes, and account health benefits along the way.

None of this requires new tools or larger budgets; it requires sequencing. Lock the master, derive the ratios, name the files, layer the copy, preview each placement, and only then scale. The payoff arrives in the same order the work was done.

## FAQ

### Q: How many aspect ratios should a mixed placement group include?

A: Prepare at least three ratios — 1:1, 4:5, and 9:16. Production cost is low, but coverage stays complete, and the system will not skip strong placements because a ratio is missing. Derive all three from a single locked master so hierarchy and brand cues stay consistent across every version.

### Q: Why is automatic adaptation not a substitute for derived versions?

A: Automatic adaptation crops around the geometric center, cannot tell where your selling-point text sits, and routinely cuts off key elements. Auto-generated template layouts also converge toward sameness, and homogeneous creatives drag CPM performance down. Treat it as an emergency fallback, with human-derived versions doing the real work.

### Q: What should stay out of the top and bottom strips in stories and reels?

A: In stories, roughly the top strip sits under the profile and account name, and the bottom section carries the reply box and CTA. Core selling points and call-to-action buttons belong in the middle band. Preview each placement before launch so nothing important is blocked or truncated.

### Q: What does the one-master-many-versions workflow actually require?

A: Lock the master at 4:5 with headline, product subject, and call-to-action positions fixed, plus brand colors and typography. Then export 1:1 and 9:16 as re-compositions rather than scalings, name files with a product_hook_ratio_language convention, and keep two to three copy alternates for later single-variable iterations.

---

**主站原文：** https://facai.lol/blog/ad-format-placement-specs-2026

**完整速查卡：** https://telegra.ph/多版位素材尺寸与安全区排障一稿多版实操指南-速查手册-12-15

**English mirror:** https://facai.lol/blog/en/ad-format-placement-specs-2026

**English cheat sheet:** https://telegra.ph/Multi-Placement-Ad-Creative-Sizes--Layout-Guide-2026-Quick-Guide-12-15

_Released under CC BY 4.0. Reuse with attribution._
