# Amazon Ad Image Prompt Generator

## Overview

Amazon Ad Image Prompt Generator is a reusable skill for turning product data into Amazon US ad image prompt packs. It is designed for sellers, designers, and prompt users who need structured, compliant, and visually focused prompts for e-commerce imagery.

The skill is optimized for:
- Amazon US listing secondary images
- Multi-variant catalogs
- Product families with color and size options
- Furniture, electronics, storage, and other feature-driven products

## Repository Contents

- `SKILL.md` - Codex skill entrypoint and operating instructions
- `templates.md` - reusable input, prompt, negative prompt, color, size, and batch table templates
- `examples.md` - sample single-product, multi-variant, and full-prompt outputs
- `README.md` - overview and installation notes

## Install

Clone this repository into your Codex skills folder:

```powershell
git clone https://github.com/siri-Lee001/Amazon-Ad-Image-Prompt-Generator.git "$env:USERPROFILE\.codex\skills\amazon-ad-image-prompt-generator"
```

On macOS or Linux:

```bash
git clone https://github.com/siri-Lee001/Amazon-Ad-Image-Prompt-Generator.git "$HOME/.codex/skills/amazon-ad-image-prompt-generator"
```

Restart Codex after installing so the new skill is picked up.

## Example Trigger

Ask Codex for:

```text
Use the Amazon Ad Image Prompt Generator skill to create a 7-image prompt table for this Amazon US product:
Product: Reversible L Shaped Desk
SKU: DESK-55-BR
Child ASIN: B0TEST123
Color: Rustic Brown
Size: 55 Inch
Bullets:
1. Built-in power outlets and USB ports
2. Raised monitor stand
3. Two-tier storage shelves
4. Reversible layout
5. Stable steel frame
```

## How It Works

### 1. Parse the product structure
The skill first identifies:
- Parent ASIN
- Child ASINs
- SKU
- Color variants
- Size variants
- Product title
- Bullet points
- Special requirements

### 2. Map benefits to visual themes
Instead of copying bullets directly, the skill converts benefits into visual themes:
- Built-in power outlets -> power convenience scene
- Raised monitor stand -> ergonomic workspace scene
- Storage shelves -> organization scene
- Reversible layout -> layout comparison scene
- Stable frame -> structure and durability scene

### 3. Generate short overlay copy
The skill creates concise English overlay text that works well in Amazon-style images.
Rules:
- Keep it short
- Keep it clear
- Use English only in the image text
- Avoid pricing, ratings, or promotional claims

### 4. Build production-ready prompts
Each prompt includes:
- Product type
- Color and size
- Scene type
- Composition guidance
- Lighting style
- Commercial photography style
- Compliance constraints

### 5. Output in reusable formats
The final result is usually delivered as:
- A table
- A prompt pack
- A negative prompt list
- A per-ASIN 7-image plan

## Default Image Set Logic

When no custom structure is provided, the skill follows this default 7-image framework:
1. Premium hero lifestyle scene
2. RGB lighting or atmosphere scene
3. Built-in power / charging scene
4. Ergonomic monitor stand scene
5. Storage / organization scene
6. Stability / structure scene
7. Size, layout, or space-fit scene

## Compliance Rules

The skill avoids:
- Chinese text inside images
- Watermarks and logos
- Price tags and discount labels
- Ratings or review claims
- Unrealistic or exaggerated product behavior
- Trademark or brand infringement

## Standard Output Fields

Recommended output fields:
- SKU
- ASIN
- Color
- Size
- Theme
- Overlay Copy
- Prompt
- Negative Prompt

## Reuse Principles

The skill is designed to be reusable across categories by changing only:
- Product type
- Feature set
- Color standard
- Size standard
- Scene emphasis

The overall prompt structure and compliance suffix should remain stable to keep the output consistent and professional.
