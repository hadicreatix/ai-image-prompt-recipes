# AI Image Prompt Recipes

![Version](https://img.shields.io/badge/version-2026.1-blue.svg) ![License](https://img.shields.io/badge/license-MIT-green.svg) ![Category](https://img.shields.io/badge/category-Generative%20AI-orange.svg)

A curated, battle-tested collection of prompt engineering recipes for visual AI models including Flux.1, Midjourney v6, and Stable Diffusion XL. This library eliminates trial-and-error by breaking visual generation into modular photographic, artistic, and technical building blocks.

Most public prompt guides rely on random buzzwords that degrade modern diffusion models. This repository uses real-world photographic terminology, physical lighting references, cinematographic lenses, and exact aspect ratios to achieve reliable, high-fidelity results on the first render.

---

## Table of Contents
- [Quick Reference Formula](#quick-reference-formula)
- [Commercial Product Photography](#commercial-product-photography)
- [Editorial Portraits and Lighting](#editorial-portraits-and-lighting)
- [Architectural and Interior Visualization](#architectural-and-interior-visualization)
- [Isometric 3D and Interface Mockups](#isometric-3d-and-interface-mockups)
- [Retro Analog and Film Emulation](#retro-analog-and-film-emulation)
- [Negative Prompts and Parameter Tuning](#negative-prompts-and-parameter-tuning)
- [How to Use](#how-to-use)
- [Contributing](#contributing)

---

## Quick Reference Formula

Modern diffusion models respond best to structured natural language rather than comma-separated keywords:

```text
[Core Subject] + [Environment / Backdrop] + [Lighting Engine] + [Camera Lens / Angle] + [Color Grading / Material Finish] --ar [Ratio] --style [Style Option]
```

- **Subject**: Specificity beats adjectives (e.g., "matte ceramic pour-over kettle" beats "beautiful coffee pot").
- **Lighting**: Specify light physics (e.g., "diffused daylight through sheer linen curtains" or "hard key light at 45 degrees").
- **Camera**: Ground the perspective (e.g., "shot on Hasselblad H6D-100c, 85mm f/1.8 lens, shallow depth of field").

---

## Commercial Product Photography

### Minimalist Skincare Bottle on Travertine
- **Prompt**: Studio product shot of an amber glass dropper bottle resting on a raw beige travertine slab. Soft directional morning light entering from the left, casting long geometric shadows. Crisp highlights along the glass rim, fine water droplets on the surface, clean minimalist off-white plaster background, shot on 90mm macro lens, f/4 aperture, sharp focus on dropper mechanism.
- **Recommended Parameters**: `--ar 4:5 --stylize 120 --v 6.1`
- **Best For**: E-commerce hero banners, social ads, cosmetic packaging previews.

### Industrial Design Wireless Headphones
- **Prompt**: Matte black over-ear modular headphones hovering slightly above a weathered concrete pedestal. Dual studio rim lighting with subtle warm amber accent from behind, sharp silver metallic headband hinges, micro-perforated memory foam ear cushions in hyper-detailed texture, dark atmospheric charcoal background with subtle volumetric haze, commercial product campaign look, 50mm prime lens.
- **Recommended Parameters**: `--ar 16:9 --stylize 150`
- **Best For**: Tech launch landing pages and investor pitch decks.

### Cold Brew Beverage Splash
- **Prompt**: Frosted glass tumbler filled with cold brew coffee and dense crystal-clear ice cubes, an energetic splash of oat milk swirling through the dark liquid in mid-action. Backlit high-speed photography capturing suspended droplets, warm backlight rimming the glass edge, condensation beads running down the exterior, dark oak tabletop, shutter speed 1/8000s, commercial beverage advertisement quality.
- **Recommended Parameters**: `--ar 1:1 --stylize 90`
- **Best For**: Food and beverage digital campaigns.

---

## Editorial Portraits and Lighting

### High-Fashion Studio Portrait with Rembrandtin Light
- **Prompt**: Close-up high-fashion editorial portrait of an elder woman with silver braided hair and deep laugh lines. High-contrast Rembrandt lighting with a defined light triangle on the shadowed cheek, charcoal wool turtleneck sweater with visible fiber weave, neutral slate gray seamless cyclorama wall, captured on medium format 100mm lens at f/2.8, unretouched natural skin texture with subtle pores.
- **Recommended Parameters**: `--ar 3:4 --stylize 80`
- **Best For**: Magazine covers, personal branding mockups, authentic storytelling.

### Cinematic Street Portrait in Rainy Tokyo
- **Prompt**: Medium waist-up shot of an artisan watchmaker walking under a clear vinyl umbrella through an evening street market in Shinjuku. Reflections of vibrant neon signage shimmering across wet asphalt, soft bokeh of golden paper lanterns in the deep background, cool cyan and tungsten color temperature balance, cinematic 35mm anamorphic lens with subtle horizontal blue flare, atmospheric mist.
- **Recommended Parameters**: `--ar 21:9 --stylize 200`
- **Best For**: Mood boards, narrative creative direction, video game worldbuilding.

---

## Architectural and Interior Visualization

### Japandi Living Pavilion
- **Prompt**: Architectural photograph of an open-concept living space blending Scandinavian minimalism and Japanese wabi-sabi design. Floor-to-ceiling sliding shoji glass panels looking out to a bamboo courtyard in soft rain. Low-slung light oak sofa, tatami floor mats, unglazed ceramic vase on a low timber coffee table, diffused overcast daylight filling the space evenly, wide-angle 24mm architectural tilt-shift lens, straight vertical lines.
- **Recommended Parameters**: `--ar 16:9 --stylize 110`
- **Best For**: Real estate marketing, architecture portfolios, interior mood boards.

### Brutalist Concrete Villa at Twilight
- **Prompt**: Twilight exterior shot of a cantilevered raw board-formed concrete residence nestled into a coastal cliffside. Warm interior lights glowing through expansive glass panels, reflecting against an infinity lap pool on the terrace. Deep indigo evening sky with faint stars, wild coastal grasses in the foreground, architectural drone capture at eye level, clean structural symmetry.
- **Recommended Parameters**: `--ar 16:9 --stylize 140`
- **Best For**: Luxury concept presentation, film location concepts.

---

## Isometric 3D and Interface Mockups

### Cloud Infrastructure Data Center
- **Prompt**: Isometric 3D miniature render of an advanced cloud server facility on a floating rounded hexagonal platform. Glowing turquoise data cables routed through glass floor channels, sleek modular server racks with blinking status LEDs, miniature cooling fans, clay-like smooth materials mixed with translucent frosted acrylic accents, clean studio lighting with soft ambient occlusion, Blender Cycles render style.
- **Recommended Parameters**: `--ar 1:1 --stylize 180`
- **Best For**: SaaS marketing illustrations, technical landing pages.

### Smart Home Dashboard Physical Diorama
- **Prompt**: Isometric cutaway view of a modern two-story smart cottage with illuminated miniature smart appliances, micro solar panels on the roof, miniature electric vehicle charging in the driveway. Clean pastel color palette of sage green, warm cream, and brushed aluminum, soft claymation aesthetic, tilt-shift miniature depth of field, bright studio fill.
- **Recommended Parameters**: `--ar 4:3 --stylize 130`
- **Best For**: Hardware product presentations, explainer graphics.

---

## Retro Analog and Film Emulation

### 1970s Kodachrome Road Trip
- **Prompt**: Vintage candid photograph of a turquoise convertible parked beside a desert highway diner in the American Southwest. Saturated Kodachrome 64 film color profile with warm yellow cast, slight halation around chrome accents, authentic mechanical grain structure, slightly faded paper edges, harsh 2 PM direct desert sun, captured on 35mm rangefinder camera.
- **Recommended Parameters**: `--ar 3:2 --stylize 250`
- **Best For**: Music album artwork, vintage lifestyle branding.

### 1990s Flash Disposable Camera Party
- **Prompt**: Candid snapshot at an intimate warehouse dinner gathering, direct on-camera flash casting sharp dark drop shadows directly behind subjects. Realistic motion blur at the frame periphery, authentic chromatic aberration, rich magenta and teal tones of Fuji Superia 400 film, unpolished spontaneous composition, authentic 1990s documentary aesthetic.
- **Recommended Parameters**: `--ar 4:3 --stylize 70`
- **Best For**: Indie streetwear lookbooks, underground event graphics.

---

## Negative Prompts and Parameter Tuning

### Standard SDXL Negative Prompt
```text
blurry, plastic skin, distorted anatomy, oversaturated, deformed digits, missing limbs, floating artifacts, poorly drawn face, artificial doll look, signature, watermark, low resolution, jpeg compression artifacts
```

### Midjourney v6 Modifier Cheat Sheet
| Goal | Recommended Parameter |
|---|---|
| Photorealistic adherence | `--style raw` |
| High creative interpretation | `--stylize 250` to `--stylize 750` |
| Exact prompt fidelity | `--stylize 50` to `--stylize 100` |
| Landscape web banner | `--ar 16:9` or `--ar 21:9` |
| Instagram Reels / Stories | `--ar 9:16` |

---

## How to Use
1. Select the recipe matching your target visual medium.
2. Copy the prompt string directly into your generator (Midjourney Discord, Flux WebUI, or ComfyUI).
3. Swap the primary subject while preserving the camera, lighting, and material descriptors to maintain photographic realism.
4. Refer to `cheatsheet/lighting-and-optics-glossary.md` in this repository for specific lens and light combinations.

---

## Contributing
Pull requests are welcome. When submitting a new recipe, please verify that the prompt generates consistent results across at least 3 separate seeds, uses genuine photographic or artistic terminology, and avoids deprecated weight tags.