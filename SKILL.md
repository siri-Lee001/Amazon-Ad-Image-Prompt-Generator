---
name: amazon-ad-image-prompt-generator
description: Turn Amazon US product information, ASIN/SKU variants, titles, bullet points, colors, and sizes into premium secondary-image prompt packs, English overlay copy, batch tables, and compliance-friendly AI image prompts. Use for 亚马逊图片提示词, Amazon ad image prompts, listing secondary image plans, prompt packs, or per-ASIN 7-image visual plans.
---
# Amazon Ad Image Prompt Generator

## Overview
A reusable skill for turning Amazon US product information into premium ad-image prompts and structured tables for secondary images, especially for furniture and other multi-variant products.

## What this skill does
- Organizes product title, bullets, and variant data
- Identifies usable feature dimensions for Amazon secondary images
- Generates short English overlay copy
- Generates premium, realistic, clean, high-end AI image prompts
- Produces batch-friendly table output for Excel/Feishu/Notion

## Best for
- Amazon US secondary image planning
- Multi-variant products
- Office furniture, home goods, electronics, storage, kitchen, and small appliances
- Products needing a premium modern lifestyle presentation

## Default output format
1. Structured product breakdown
2. Image theme plan
3. English overlay copy
4. AI prompts
5. Batch table version

## Input fields
### Required
- Product title
- Bullet points or feature highlights
- Variant data: SKU, child ASIN, color, size
- Desired output type: prompts only / prompt table / batch table

### Optional
- Amazon listing URL
- Product images
- Output size (default 1600×1600)
- Image count per child ASIN (default 7)
- Language preference (default English only)

## Workflow
### 1. Understand product structure
- Identify parent/child ASIN relationship
- Extract color, size, and SKU for each child
- Separate universal features from variant-specific features
- Decide which features fit scenes vs infographics

### 2. Summarize feature dimensions
Common dimensions for Amazon secondary images:
- Visual mood
- Functional features
- Space-saving benefits
- Storage benefits
- Stability and durability
- Structural flexibility
- Size comparisons

### 3. Match image themes
Default 7-image sequence per child ASIN:
1. Premium hero lifestyle scene
2. RGB / lighting scene
3. Built-in power scene
4. Monitor riser / ergonomic scene
5. Storage scene
6. Stability / durability scene
7. Small-space / reversible / size advantage scene

### 4. Generate English overlay copy
Rules:
- English only
- Short, clear, and easy to overlay
- Avoid exaggerated, medical, absolute, or policy-risky claims
- No price, discount, ratings, or ranking language

Example overlay copy:
- Dynamic RGB Lighting
- Built-In Power Station
- Raised Monitor Stand
- Smart 2-Tier Storage
- Stable Steel Frame
- Fits Small Corners
- Reversible Layout

### 5. Generate AI prompts
Each prompt should include:
- Product type
- Color
- Size
- Scene type
- Composition requirements
- Amazon listing secondary image style
- 1600x1600 square image
- no Chinese text / no Chinese characters
- premium / realistic / clean / high-end

## Standard output structure
### Single child ASIN
- SKU
- Child ASIN
- Color
- Size
- Image theme
- English copy
- AI prompt

### Batch output
- One row per image theme
- Seven rows per child ASIN
- Easy to paste into Excel, Feishu Sheets, or Notion

## Prompt writing rules
### Must include
- premium / high-end / realistic / clean / modern
- Amazon listing secondary image style
- 1600x1600 square image
- no Chinese text, no Chinese characters
- product must be clearly visible and accurate

### Recommended additions
- soft natural daylight
- subtle RGB ambient lighting
- modern American home office
- organized workspace
- realistic shadows
- sharp focus
- clean composition

### Avoid
- Chinese text / Chinese characters
- watermark / logo / badge / review count / price tag
- best seller / no.1 / top rated
- exaggerated load-bearing claims
- fake functionality
- real brand logos

## Color template mapping
- Rustic Brown → rustic brown wood grain desktop with black metal frame
- Black → matte black desktop with black metal frame
- White → clean white desktop with white metal frame

## Size template mapping
- 43 Inch → compact 43-inch L shaped desk
- 47 Inch → spacious 47-inch L shaped desk
- 55 Inch → reversible 55-inch L shaped desk
- 60 Inch → full-size 60-inch L shaped desk

## Scene library
1. Premium hero scene
2. RGB lighting scene
3. Built-in power scene
4. Monitor riser scene
5. 2-tier storage scene
6. Stability / durability scene
7. Special feature scene for size or layout advantages

## Compliance constraints
- No Chinese text in images
- No irrelevant brand elements
- No exaggerated claims
- Do not violate Amazon listing policies
- Do not generate main-image-violating content
- This skill is for secondary images only

## Recommended defaults
- Aspect ratio: 1:1
- Resolution: 1600×1600
- Language: English
- Style: American, modern, premium, realistic
- Output: Table + Prompt

## Reusable prompt suffix
Amazon listing secondary image style, premium e-commerce advertising photography, ultra realistic product rendering, 1600x1600 square image, clean composition, sharp focus, high-end lighting, no Chinese text, no Chinese characters, no watermarks, no logos, no badges, no reviews, no price tags, no discount labels, no exaggerated claims, no clutter, no people blocking the product, product must be clearly visible and accurate.

## Interaction guideline
When the user provides full product info, output in this order:
1. Structured breakdown
2. Image theme plan
3. English copy
4. AI prompts
5. Batch table version

When the user only says “整理一下”, prioritize:
- Copy-ready table
- Designer / AI generation friendly version

## Example task template
User input:
- Amazon link
- parent ASIN
- 9 child ASINs
- title and bullets

Recommended output:
- 1 skill instruction document
- 1 batch prompt table
- 1 compliance negative-word list
- 1 recommended usage order guide
