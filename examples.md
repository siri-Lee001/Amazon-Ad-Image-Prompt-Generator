# Amazon Ad Image Prompt Generator - examples

## Example 1: Single Product Output

### Input
```text
Platform: Amazon US
Parent ASIN: B0XXXXXXX1
Child ASIN: B0XXXXXXX2
SKU: DESK-55-BR
Product Title: Reversible L Shaped Desk with Power Outlets and Monitor Stand
Color: Rustic Brown
Size: 55 Inch
Bullet Points:
1. Built-in power outlets and USB ports
2. Raised monitor stand for ergonomic use
3. Two-tier storage shelves
4. Reversible layout design
5. Stable steel frame structure
Target Image Count: 7
```

### Output Example
```text
| Theme | Overlay Copy | Prompt Summary |
|-------|--------------|----------------|
| Premium Hero Scene | Premium Workstation | Modern home office scene, rustic brown desk, elegant decor, clean lighting |
| RGB Lighting | Dynamic RGB Lighting | Gaming-inspired desk setup with RGB mood lighting and premium reflections |
| Built-In Power | Built-In Power Station | Show outlets and USB ports clearly on a tidy desktop |
| Monitor Stand / Ergonomics | Raised Monitor Stand | Emphasize improved eye level and ergonomic workspace layout |
| Storage / Organization | Smart 2-Tier Storage | Highlight shelves with books, decor, and office accessories |
| Stability / Structure | Stable Steel Frame | Showcase steel frame, strong support, and premium build quality |
| Size / Layout / Space Fit | Fits Small Corners | Demonstrate reversible layout and compact room fit |
```

## Example 2: Multi-Variant Batch Output

### Input
```text
Platform: Amazon US
Parent ASIN: B0PARENT01
Child ASINs:
- B0BLACK01 / SKU: DESK-55-BL / Color: Black / Size: 55 Inch
- B0BROWN01 / SKU: DESK-55-BR / Color: Rustic Brown / Size: 55 Inch
- B0WHITE01 / SKU: DESK-55-WH / Color: White / Size: 55 Inch
Product Title: Reversible L Shaped Desk with Power Outlets and Storage
Bullet Points: Built-in power, monitor stand, storage shelves, stable steel frame
Target Image Count: 7 per child
```

### Output Example
```text
| SKU | ASIN | Color | Size | Theme | Overlay Copy |
|-----|------|-------|------|-------|--------------|
| DESK-55-BL | B0BLACK01 | Black | 55 Inch | Premium Hero Scene | Premium Workstation |
| DESK-55-BL | B0BLACK01 | Black | 55 Inch | Built-In Power | Built-In Power Station |
| DESK-55-BL | B0BLACK01 | Black | 55 Inch | Monitor Stand / Ergonomics | Raised Monitor Stand |
| DESK-55-BR | B0BROWN01 | Rustic Brown | 55 Inch | Premium Hero Scene | Premium Workstation |
| DESK-55-BR | B0BROWN01 | Rustic Brown | 55 Inch | Storage / Organization | Smart 2-Tier Storage |
| DESK-55-WH | B0WHITE01 | White | 55 Inch | Stability / Structure | Stable Steel Frame |
```

## Example 3: Different Size Variants

### Input
```text
Product Family: L Shaped Desk
Variants:
- 43 Inch / Rustic Brown
- 47 Inch / Black
- 55 Inch / Rustic Brown
- 60 Inch / White
Main Benefits: space saving, ergonomic monitor stand, storage shelves, built-in power
```

### Output Example
```text
43 Inch:
- Fits Small Corners
- Compact 43-inch L shaped desk in a small home office corner

47 Inch:
- Spacious Workspace
- 47-inch desk shown in a balanced modern office layout

55 Inch:
- Reversible Layout
- 55-inch reversible desk with dual-use corner arrangement

60 Inch:
- Full-Size Workstation
- Large 60-inch desk for dual monitors and multi-device setup
```

## Example 4: Full Prompt Example - Built-In Power

```text
Create a premium product showcase for a reversible L shaped desk in rustic brown and 55 inch. Show the desk in a modern home office with a laptop, smartphone, coffee mug, and neatly arranged cables. Clearly display built-in power outlets and USB charging ports, with a tidy desktop setup, realistic cable arrangement, and a practical modern home office atmosphere. Add elegant English text overlay only: “Built-In Power Station”. The product should feel premium, realistic, clean, modern, and suitable for American Amazon shoppers.

Amazon listing secondary image style, premium e-commerce advertising photography, ultra realistic product rendering, 1600x1600 square image, clean composition, sharp focus, high-end lighting, no Chinese text, no Chinese characters, no watermarks, no logos, no badges, no reviews, no price tags, no discount labels, no exaggerated claims, no clutter, no people blocking the product, product must be clearly visible and accurate.
```

## Example 5: Full Prompt Example - Storage / Organization

```text
Create a storage-focused scene for a reversible L shaped desk in black and 55 inch. Showcase the shelves, organization potential, books, decor, and accessories arranged neatly. The image should emphasize efficiency, order, and premium modern furniture design. Add elegant English text overlay only: “Smart 2-Tier Storage”. The product should feel premium, realistic, clean, modern, and suitable for American Amazon shoppers.

Amazon listing secondary image style, premium e-commerce advertising photography, ultra realistic product rendering, 1600x1600 square image, clean composition, sharp focus, high-end lighting, no Chinese text, no Chinese characters, no watermarks, no logos, no badges, no reviews, no price tags, no discount labels, no exaggerated claims, no clutter, no people blocking the product, product must be clearly visible and accurate.
```

## Example 6: Negative Prompt Example

```text
Chinese text, Chinese characters, watermark, logo, real brand logo, price tag, discount badge, star rating, review count, best seller badge, medical claims, exaggerated load, person standing on desk, messy cables, cluttered room, unrealistic product shape, wrong desk color, wrong frame color, missing shelves, missing monitor stand, missing power outlet, distorted furniture, blurry image, low resolution, cartoon style, cheap plastic look.
```

## Example 7: Copyable Batch Table

```text
| SKU | ASIN | Color | Size | Theme | Overlay Copy | Prompt |
|-----|------|-------|------|-------|--------------|--------|
| DESK-55-BR | B0BROWN01 | Rustic Brown | 55 Inch | Premium Hero Scene | Premium Workstation | [prompt...] |
| DESK-55-BR | B0BROWN01 | Rustic Brown | 55 Inch | Built-In Power | Built-In Power Station | [prompt...] |
| DESK-55-BR | B0BROWN01 | Rustic Brown | 55 Inch | Monitor Stand / Ergonomics | Raised Monitor Stand | [prompt...] |
| DESK-55-BR | B0BROWN01 | Rustic Brown | 55 Inch | Storage / Organization | Smart 2-Tier Storage | [prompt...] |
| DESK-55-BR | B0BROWN01 | Rustic Brown | 55 Inch | Stability / Structure | Stable Steel Frame | [prompt...] |
| DESK-55-BR | B0BROWN01 | Rustic Brown | 55 Inch | Size / Layout / Space Fit | Fits Small Corners | [prompt...] |
```

## Example 8: Benefit-to-Theme Mapping

### Input
```text
Built-in power, storage shelves, ergonomic monitor stand, reversible layout, stable steel frame
```

### Output Mapping
```text
1. Built-In Power -> Built-In Power Station
2. Storage Shelves -> Smart 2-Tier Storage
3. Ergonomic Monitor Stand -> Raised Monitor Stand
4. Reversible Layout -> Reversible Layout
5. Stable Steel Frame -> Stable Steel Frame
```

## Example 9: Color and Size Only

### Input
```text
Color: White
Size: 60 Inch
Product: L Shaped Desk
```

### Output Example
```text
Create a full-size reversible 60-inch L shaped desk in clean white desktop with white metal frame. Use a premium home office scene, bright natural lighting, and modern minimal decor. Add elegant English text overlay only: “Full-Size Workstation”.
```

## Example 10: Parent ASIN Page Planning

### Input
```text
Parent ASIN: B0PARENT01
Child ASINs:
- Black 55 Inch
- Rustic Brown 55 Inch
- White 55 Inch
Goal: show color variants and space fit
```

### Output Planning
```text
- Main Brand Hero Scene
- Three Color Variant Comparison
- Reversible Layout Demo
- Workspace Size Fit Demo
- Storage and Power Highlight
```

## Example Summary

These examples demonstrate how the skill transforms product data into prompt-ready image plans. They show the expected input structure, the visual-theme mapping logic, and the final output format for both single-product and batch workflows.
