# Bonsai Image Generation Guide

## Overview
This document describes how to generate unique bonsai images for the info bio modals in the Garden tab.

## Style Reference
The images use a Studio Ghibli-inspired anime/watercolor aesthetic with the following characteristics:

### Visual Style
- **Art style**: Anime watercolor, soft edges, hand-painted feel
- **Color palette**: Muted earth tones, warm natural colors
- **Lighting**: Soft, atmospheric (morning mist, golden hour, filtered light)
- **Detail level**: High detail on the tree, softer backgrounds

### Composition Elements
- Bonsai tree in a characteristic pot (ceramic, terracotta, stone, etc.)
- Beautiful background setting (not just plain backgrounds)
- Atmospheric effects (mist, light rays, falling petals/leaves)
- No text or labels in the image

## Background Setting Ideas
To make each image unique and captivating:

1. **Traditional Japanese Settings**
   - Tea house interiors with shoji screens
   - Zen garden courtyards with raked gravel
   - Temple gardens with stone lanterns
   - Mountain cabin verandas

2. **Natural Landscapes**
   - Misty bamboo forests
   - Mountain streams with snow-capped peaks
   - Coastal cliffs at sunset
   - Forest clearings with dappled light

3. **Atmospheric Scenes**
   - Winter twilight with snow
   - Autumn lakeside with reflections
   - Spring gardens with falling petals
   - Foggy ancient ruins

## Prompt Template

```
Anime-style illustration of a [SPECIES NAME] bonsai ([SCIENTIFIC NAME]) in a [POT DESCRIPTION]. 
The tree has [DISTINCTIVE FEATURES], [SETTING DESCRIPTION]. 
Studio Ghibli-inspired watercolor aesthetic with [ATMOSPHERE/MOOD]. 
No text or labels.
```

## Example Prompts

### Japanese Winterberry
```
Anime-style illustration of a Japanese Winterberry bonsai (Ilex serrata) in a dark ceramic pot. 
The tree has bare twisted branches covered in clusters of bright red berries, leaves fallen, 
set against a stark winter twilight with a traditional Japanese farmhouse in the background, 
snow gently falling. Studio Ghibli-inspired watercolor aesthetic with dramatic winter atmosphere. 
No text or labels.
```

### Satsuki Azalea
```
Anime-style illustration of a Satsuki Azalea bonsai (Rhododendron indicum) in a glazed blue ceramic pot. 
The tree is covered in vibrant pink and magenta flowers, creating a cascade of blooms, 
displayed on an ancient stone pedestal in a traditional courtyard garden with a small koi pond visible. 
Late spring atmosphere with petals floating in the air. Studio Ghibli-inspired watercolor aesthetic. 
No text or labels.
```

### Mountain Maple
```
Anime-style illustration of a Mountain Maple bonsai (Acer palmatum dissectum) in a jade green glazed pot. 
The tree has extremely delicate, lacey, deeply dissected leaves in brilliant red-orange autumn color, 
cascading gracefully, displayed on a wooden platform beside a serene mountain lake reflecting autumn colors. 
Studio Ghibli-inspired watercolor aesthetic with vibrant fall palette. 
No text or labels.
```

## Species-Specific Features to Include

| Species | Distinctive Features | Season/Mood |
|---------|---------------------|-------------|
| Pine varieties | Needle clusters, aged bark, deadwood | Year-round, dignified |
| Maples | Delicate leaves, vivid colors | Autumn peak, dynamic |
| Flowering trees | Blossoms, graceful branches | Spring, romantic |
| Fruit trees | Colorful fruits, harvest feeling | Autumn, abundant |
| Junipers | Scale foliage, dramatic deadwood | Dramatic, ancient |
| Deciduous | Fine branching, seasonal changes | Varies by season |

## File Naming Convention
`bonsai_[species_key]_anime.png`

Example: `bonsai_japanese_winterberry_anime.png`

The species_key should match the `imageKey` field in `constants/bonsaiCatalog.ts`.

## Integration
After generating an image:

1. Save to `/assets/bonsai/` folder
2. Add import in `/constants/bonsaiImages.ts`
3. Add mapping in `BONSAI_IMAGES` object

## Current Status
All 50 species now have unique anime-style images generated with this approach.
