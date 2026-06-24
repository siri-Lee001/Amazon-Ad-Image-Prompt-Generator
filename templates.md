# Amazon Ad Image Prompt Generator - templates

## 1. Standard Input Template

```text
Platform: Amazon US
Parent ASIN:
Child ASINs:
SKU(s):
Product Title:
Color(s):
Size(s):
Bullet Points:
Main Selling Points:
Target Image Count: 7
Output Format: Table / Markdown / CSV-style
Special Requests:
```

## 2. Product Information Table Template

```text
| Field | Value |
|------|------|
| Platform | Amazon US |
| Parent ASIN |  |
| Child ASIN |  |
| SKU |  |
| Product Type |  |
| Color |  |
| Size |  |
| Title |  |
| Bullet 1 |  |
| Bullet 2 |  |
| Bullet 3 |  |
| Bullet 4 |  |
| Bullet 5 |  |
| Core Benefits |  |
| Visual Priority |  |
| Output Count | 7 |
```

## 3. Default 7-Image Theme Templates

### Template 01 - Premium Hero Scene
**Use case:** Brand-first lifestyle image

```text
Theme: Premium Hero Scene
Overlay Copy: Premium Workstation
Prompt Core: Create a premium lifestyle office scene for a [product type] in [color] and [size]. Show the desk in a modern home office with elegant decor, natural lighting, clean background, realistic shadows, and a high-end commercial photography style. The product should feel premium, spacious, and suitable for American Amazon shoppers.
```

### Template 02 - RGB Lighting
**Use case:** Gaming atmosphere and ambient lighting

```text
Theme: RGB Lighting
Overlay Copy: Dynamic RGB Lighting
Prompt Core: Create a premium gaming-inspired scene for a [product type] in [color] and [size]. Highlight vibrant RGB lighting effects, dramatic but clean lighting, modern gaming accessories, realistic reflections, and a premium Amazon listing secondary image style.
```

### Template 03 - Built-In Power
**Use case:** Outlets and USB convenience

```text
Theme: Built-In Power
Overlay Copy: Built-In Power Station
Prompt Core: Create a clean product showcase for a [product type] in [color] and [size]. Clearly display built-in outlets and USB charging ports, with a tidy desktop setup, realistic cable arrangement, and a practical modern home office atmosphere.
```

### Template 04 - Monitor Stand / Ergonomics
**Use case:** Height, comfort, and ergonomic use

```text
Theme: Monitor Stand / Ergonomics
Overlay Copy: Raised Monitor Stand
Prompt Core: Create an ergonomic office scene for a [product type] in [color] and [size]. Highlight the raised monitor stand, improved eye level, comfortable workspace, and organized desktop layout. Use premium lighting, realistic product scale, and a clean e-commerce visual style.
```

### Template 05 - Storage / Organization
**Use case:** Shelves and organization

```text
Theme: Storage / Organization
Overlay Copy: Smart 2-Tier Storage
Prompt Core: Create a storage-focused scene for a [product type] in [color] and [size]. Showcase the shelves, organization potential, books, decor, and accessories arranged neatly. The image should emphasize efficiency, order, and premium modern furniture design.
```

### Template 06 - Stability / Structure
**Use case:** Durability and support

```text
Theme: Stability / Structure
Overlay Copy: Stable Steel Frame
Prompt Core: Create a structure-focused product scene for a [product type] in [color] and [size]. Show the steel frame, stable build, robust tabletop, and solid support structure. Use a clean studio-like environment and premium product advertising style.
```

### Template 07 - Size / Layout / Space Fit
**Use case:** Small-space fit and reversible layout

```text
Theme: Size / Layout / Space Fit
Overlay Copy: Fits Small Corners
Prompt Core: Create a space-saving scene for a [product type] in [color] and [size]. Show how the desk fits into a small room corner or versatile workspace, with clear spatial composition, accurate product scale, and a premium Amazon listing secondary image look.
```

## 4. Standard Prompt Assembly Template

```text
[Theme].
Create a premium [scene type] for a [product type] in [color] and [size]. Show the product in a [room type] with [key props]. Highlight [main benefit]. Use [lighting style] and [composition style]. Add elegant English text overlay only: “[overlay copy]”. The product should feel premium, realistic, clean, modern, and suitable for American Amazon shoppers.

Amazon listing secondary image style, premium e-commerce advertising photography, ultra realistic product rendering, 1600x1600 square image, clean composition, sharp focus, high-end lighting, no Chinese text, no Chinese characters, no watermarks, no logos, no badges, no reviews, no price tags, no discount labels, no exaggerated claims, no clutter, no people blocking the product, product must be clearly visible and accurate.
```

## 5. Negative Prompt Template

```text
Chinese text, Chinese characters, watermark, logo, real brand logo, price tag, discount badge, star rating, review count, best seller badge, medical claims, exaggerated load, person standing on desk, messy cables, cluttered room, unrealistic product shape, wrong desk color, wrong frame color, missing shelves, missing monitor stand, missing power outlet, distorted furniture, blurry image, low resolution, cartoon style, cheap plastic look.
```

## 6. Color Templates

### Rustic Brown
```text
rustic brown wood grain desktop with black metal frame
```

### Black
```text
matte black desktop with black metal frame
```

### White
```text
clean white desktop with white metal frame
```

## 7. Size Templates

### 43 inch
```text
compact 43-inch L shaped desk
```

### 47 inch
```text
spacious 47-inch L shaped desk
```

### 55 inch
```text
reversible 55-inch L shaped desk
```

### 60 inch
```text
full-size reversible 60-inch L shaped desk
```

## 8. Batch Output Table Template

```text
| SKU | ASIN | Color | Size | Theme | Overlay Copy | Prompt |
|-----|------|-------|------|-------|--------------|--------|
|     |      |       |      | Premium Hero Scene | Premium Workstation | ... |
|     |      |       |      | RGB Lighting | Dynamic RGB Lighting | ... |
|     |      |       |      | Built-In Power | Built-In Power Station | ... |
|     |      |       |      | Monitor Stand / Ergonomics | Raised Monitor Stand | ... |
|     |      |       |      | Storage / Organization | Smart 2-Tier Storage | ... |
|     |      |       |      | Stability / Structure | Stable Steel Frame | ... |
|     |      |       |      | Size / Layout / Space Fit | Fits Small Corners | ... |
```

## 9. Compliance Suffix Template

```text
Amazon listing secondary image style, premium e-commerce advertising photography, ultra realistic product rendering, 1600x1600 square image, clean composition, sharp focus, high-end lighting, no Chinese text, no Chinese characters, no watermarks, no logos, no badges, no reviews, no price tags, no discount labels, no exaggerated claims, no clutter, product must be clearly visible and accurate.
```

## 10. Quick Conversion Template

### Input
```text
Product: Reversible L Shaped Desk
Color: Rustic Brown
Size: 55 Inch
Benefit: Built-in power, storage shelves, monitor stand, stable steel frame
```

### Output
```text
1. Premium Hero Scene - Premium Workstation
2. RGB Lighting - Dynamic RGB Lighting
3. Built-In Power - Built-In Power Station
4. Monitor Stand / Ergonomics - Raised Monitor Stand
5. Storage / Organization - Smart 2-Tier Storage
6. Stability / Structure - Stable Steel Frame
7. Size / Layout / Space Fit - Fits Small Corners
```
