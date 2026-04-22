# Image Format Guide for Custom Login Module

## Overview

When adding images to the Custom Login module, you must choose the correct image format based on the layout you want to use. There are two main aspect ratios available:

- **1:1 (Square)** – For grid and portrait layouts
- **9:16 (Vertical)** – For portrait and full-screen layouts

## Choosing Your Format

### 1:1 Square Format
**Best for:** Grid layouts, portrait displays, and icon-based designs

**Recommended resolution:** 720 × 720 px (or larger in multiples: 1440 × 1440 px, 2160 × 2160 px)

Use this format when you want equal width and height, creating a square image.

**Example use cases:**
- Welcome grid displays
- Character portraits
- Icon collections

### 9:16 Vertical Format
**Best for:** Full-screen backgrounds, portrait-oriented screens, and immersive experiences

**Recommended resolutions:**
- 720 × 1280 px
- 1080 × 1920 px
- 1440 × 2560 px
- 2160 × 3840 px

Use this format when you want a tall, vertical image that fills the screen height.

**Example use cases:**
- Full-screen welcome backgrounds
- Vertical landscape displays
- Portrait mode interfaces

## Getting Started

To reference the correct format for your images:

1. **Check the template files** included in the module:
   - [template-1-1.jpg](docs/template-1-1.jpg) – Use this as a reference for 1:1 square images
   - [template-1-1.jpg](docs/template-9-16.jpg) – Use these as references for vertical images

2. **Match your images** to the exact dimensions of the template you choose

3. **Maintain aspect ratio** – Do not stretch or distort images; always use the proper aspect ratio for your layout

## Tips

- **Always prepare images** at the correct aspect ratio *before* adding them to the module
- **Use image editors** (Photoshop, GIMP, Canva, etc.) to crop or resize to the proper dimensions
- **Test your images** in the actual module layout to ensure they display correctly
- **Higher resolutions** provide better quality but use more disk space – choose appropriately for your needs

## Common Mistakes to Avoid

❌ Stretching a 1:1 image to fit a 9:16 space (causes distortion)  
❌ Cropping images to the wrong ratio (causes content loss)  
❌ Mixing aspect ratios within the same layout (causes inconsistent appearance)

## Need Help?

If you're unsure which format to use, ask yourself:
- **"Will this image fill the entire screen vertically?"** → Use **9:16**
- **"Will this image appear in a grid or as a square item?"** → Use **1:1**
