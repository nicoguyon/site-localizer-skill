# Site Localizer — Clone & Localize Any Website to Any City

## Trigger
When the user says: "localise [URL] to [CITY]", "clone [site] for [city]", "adapt this site for [country]", or any variation of localizing/cloning a website to a different city/country.

## What This Skill Does
Clone a website and localize it to a target city by:
1. Scraping the original site HTML + extracting all images
2. Translating all text to the local language
3. Regenerating EVERY image with AI: same poses, same products, same compositions — but different models matching the local ethnicity and different city backgrounds
4. Upscaling all images to 4K quality
5. Hosting images on cloud storage (Cloudflare R2 or any S3-compatible service)
6. Producing a pixel-perfect localized clone

---

## CRITICAL: Image Generation Method

### The Golden Rule
**Use IMAGE-TO-IMAGE, never text-only.** Always send the original image as reference input to the AI. The model must SEE the original to reproduce it faithfully.

### Model Selection
| Situation | Model |
|-----------|-------|
| All localization images | `gemini-3-pro-image-preview` (best quality) |
| Quick tests/drafts | `gemini-3.1-flash-image-preview` |

### API Key
```
Set environment variable: GEMINI_API_KEY
```

### The Perfect Prompt Structure

**SHORT AND NATURAL prompts work BETTER than over-constrained ones.**

```
Recreate this exact fashion/product photograph with these precise changes:

KEEP EXACTLY THE SAME:
- [Describe the product: shape, color, material, details]
- [Describe the pose: specific body position, arm placement, gaze direction]
- [Describe the outfit: exact clothing items and colors]
- [Describe the composition: framing, angle, crop]
- [Describe the lighting: warm/cool, natural/studio, mood]
- [Describe the style: editorial, lifestyle, product shot]

CHANGE ONLY:
- The model: replace with [ethnicity/age/hair description matching target city]
- The background: replace with [target city architecture/setting]

This is a [luxury/premium/etc] campaign photo. Maintain the exact same quality.
```

### LESSONS LEARNED (from real testing)

1. **Short prompts > Long prompts**: A natural 10-line prompt produces more faithful results than a 20-constraint checklist. The model gets "distracted" by too many rules and loses focus on the product.

2. **"KEEP EXACTLY" / "CHANGE ONLY"**: This two-part structure is the sweet spot. It tells the AI what to preserve vs what to modify.

3. **Product fidelity is #1 priority**: The product (bag, shoe, watch, etc.) MUST look identical. Always describe its shape, color, material, and hardware in the KEEP section.

4. **Best-of-3 selection**: ALWAYS generate 3 variants of the main product images. Auto-select based on: (a) product fidelity, (b) pose match to reference, (c) background quality. Or let the user pick.

5. **No text in overlay images**: For images that will have HTML text overlaid (hero banners, newsletter sections), add "CRITICAL: Do NOT include ANY text, words, letters, logos, or brand names in the image."

6. **Aspect ratios matter**: Match the original image's aspect ratio exactly:
   - Portrait product shots: `3:4`
   - Hero banners: `16:9`
   - Instagram grid: `1:1`
   - Story format: `9:16`

7. **Character consistency**: Generate a reference portrait first, then use it as an additional input for all subsequent images to maintain the same face across the entire site.

---

## Complete Pipeline

### Step 1: Scrape & Analyze the Original Site

```bash
# Save the original HTML
curl -L "https://example.com" -o original.html

# Extract all image URLs
grep -oP 'src="[^"]*\.(jpg|png|webp)"' original.html
grep -oP 'background-image:\s*url\([^)]*\)' original.html
```

Create a mapping table of ALL images with their role:
| Image | Role | Has overlay text? | Aspect ratio |
|-------|------|-------------------|-------------|
| hero.jpg | Hero banner | YES | 16:9 |
| product1.jpg | Product card | NO | 3:4 |
| ...

### Step 2: Download All Reference Images

```python
import urllib.request
from pathlib import Path

REF_DIR = Path("references")
REF_DIR.mkdir(exist_ok=True)

images = {
    "hero.jpg": "https://original-site.com/cdn/hero.jpg",
    "product1.jpg": "https://original-site.com/cdn/product1.jpg",
    # ... all images
}

for name, url in images.items():
    req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
    data = urllib.request.urlopen(req).read()
    (REF_DIR / name).write_bytes(data)
```

### Step 3: Define Target City Profile

Based on the target city, define:

```python
CITY_PROFILES = {
    "tokyo": {
        "language": "ja",
        "model_description": "a young Japanese woman (age 25-30) with straight black hair (shoulder-length bob with bangs)",
        "background_style": "modern Tokyo architecture (clean concrete, glass facades, minimalist Japanese urban design)",
        "cultural_elements": "cherry blossoms, lanterns, minimalist aesthetic",
        "currency": "¥",
        "font_addition": "Noto Sans JP",
    },
    "new-york": {
        "language": "en",
        "model_description": "a young African-American woman (age 25-30) with natural curly hair",
        "background_style": "New York City architecture (brownstones, SoHo cast-iron buildings, Brooklyn Bridge area)",
        "cultural_elements": "yellow cabs, fire escapes, industrial chic",
        "currency": "$",
        "font_addition": None,
    },
    "milan": {
        "language": "it",
        "model_description": "a young Italian woman (age 25-30) with dark wavy hair",
        "background_style": "Milan architecture (Brera district, Navigli canals, elegant palazzo facades)",
        "cultural_elements": "cobblestones, espresso bars, Renaissance details",
        "currency": "€",
        "font_addition": None,
    },
    "seoul": {
        "language": "ko",
        "model_description": "a young Korean woman (age 25-30) with straight black hair (long with curtain bangs)",
        "background_style": "Seoul architecture (Gangnam modern buildings, Bukchon hanok village, Cheongdam luxury district)",
        "cultural_elements": "neon signs, traditional meets modern",
        "currency": "₩",
        "font_addition": "Noto Sans KR",
    },
    "london": {
        "language": "en",
        "model_description": "a young British woman (age 25-30) with auburn hair",
        "background_style": "London architecture (Notting Hill pastel houses, Mayfair townhouses, South Bank concrete)",
        "cultural_elements": "red phone booths, Victorian details, overcast sky",
        "currency": "£",
        "font_addition": None,
    },
    "dubai": {
        "language": "ar",
        "model_description": "a young Emirati woman (age 25-30) with long dark hair, elegant",
        "background_style": "Dubai architecture (DIFC modern towers, Al Fahidi historic district, desert luxury resorts)",
        "cultural_elements": "golden light, luxury, desert palette",
        "currency": "AED",
        "font_addition": "Noto Sans Arabic",
    },
    "mumbai": {
        "language": "hi",
        "model_description": "a young Indian woman (age 25-30) with long dark hair",
        "background_style": "Mumbai architecture (Colaba heritage buildings, Bandra Bandstand, Art Deco facades)",
        "cultural_elements": "vibrant colors, colonial architecture, tropical light",
        "currency": "₹",
        "font_addition": "Noto Sans Devanagari",
    },
    "rio": {
        "language": "pt-BR",
        "model_description": "a young Brazilian woman (age 25-30) with dark curly hair",
        "background_style": "Rio de Janeiro (Ipanema sidewalk mosaics, Leblon boutiques, Santa Teresa cobblestones)",
        "cultural_elements": "tropical light, palm trees, vibrant energy",
        "currency": "R$",
        "font_addition": None,
    },
}
```

### Step 4: Generate Images (Best-of-3)

```python
import os
from google import genai
from google.genai import types
import pathlib, time

client = genai.Client(api_key=os.environ["GEMINI_API_KEY"])
MODEL = "gemini-3-pro-image-preview"

def generate_image(ref_path, prompt, aspect_ratio, output_path, variants=3):
    """Generate N variants of an image using image-to-image."""
    ref_bytes = pathlib.Path(ref_path).read_bytes()
    results = []

    for i in range(1, variants + 1):
        out = output_path.parent / f"{output_path.stem}_best_{i}{output_path.suffix}"
        print(f"  [{i}/{variants}]...", end=" ", flush=True)

        try:
            response = client.models.generate_content(
                model=MODEL,
                contents=[
                    types.Part.from_bytes(data=ref_bytes, mime_type="image/jpeg"),
                    prompt
                ],
                config=types.GenerateContentConfig(
                    response_modalities=["IMAGE", "TEXT"],
                    image_config=types.ImageConfig(aspect_ratio=aspect_ratio)
                )
            )
            for part in response.candidates[0].content.parts:
                if part.inline_data:
                    out.write_bytes(part.inline_data.data)
                    print(f"OK ({len(part.inline_data.data)//1024}KB)")
                    results.append(out)
                    break
            time.sleep(3)
        except Exception as e:
            print(f"ERROR: {e}")
            time.sleep(5)

    return results
```

### Step 5: User Selects Best Variants

For each image, open the reference + 3 variants and let the user choose:
```bash
open references/product1.jpg
open generated/product1_best_1.png
open generated/product1_best_2.png
open generated/product1_best_3.png
```

Copy winner as the final version:
```python
import shutil
shutil.copy2("generated/product1_best_3.png", "generated/product1.png")
```

### Step 6: Upscale with Freepik Magnific Precision

```python
import os, base64, json, urllib.request, time

FREEPIK_KEY = os.environ["FREEPIK_API_KEY"]

def upscale_image(input_path, output_path):
    """Upscale an image 2x using Freepik Magnific Precision (magnific_sharpy engine)."""
    b64 = base64.b64encode(input_path.read_bytes()).decode()

    # Start task
    data = json.dumps({
        "image": f"data:image/png;base64,{b64}",
        "scale_factor": "2x",
        "engine": "magnific_sharpy"
    }).encode()
    req = urllib.request.Request("https://api.freepik.com/v1/ai/image-upscaler", data=data, method="POST")
    req.add_header("x-freepik-api-key", FREEPIK_KEY)
    req.add_header("Content-Type", "application/json")
    result = json.loads(urllib.request.urlopen(req).read())
    task_id = result["data"]["task_id"]

    # Poll for completion
    for _ in range(60):
        time.sleep(5)
        req2 = urllib.request.Request(f"https://api.freepik.com/v1/ai/image-upscaler/{task_id}")
        req2.add_header("x-freepik-api-key", FREEPIK_KEY)
        st = json.loads(urllib.request.urlopen(req2).read())
        if st["data"]["status"] == "COMPLETED":
            url = st["data"]["generated"][0]  # NOTE: generated[] contains direct URL strings
            img_req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
            output_path.write_bytes(urllib.request.urlopen(img_req).read())
            return True
        elif st["data"]["status"] in ("FAILED", "ERROR"):
            return False
    return False
```

### Step 7: Upload to Cloud Storage (S3-compatible)

```python
import os
import boto3

s3 = boto3.client('s3',
    region_name='auto',
    endpoint_url=os.environ["R2_ENDPOINT"],
    aws_access_key_id=os.environ["R2_ACCESS_KEY_ID"],
    aws_secret_access_key=os.environ["R2_SECRET_ACCESS_KEY"],
)

BUCKET = os.environ["R2_BUCKET_NAME"]
PUBLIC_URL = os.environ["R2_PUBLIC_URL"]

def upload_to_r2(file_path, prefix):
    key = f"{prefix}/{file_path.name}"
    s3.upload_fileobj(
        open(file_path, 'rb'), BUCKET, key,
        ExtraArgs={'ContentType': 'image/png', 'CacheControl': 'public, max-age=31536000'}
    )
    return f"{PUBLIC_URL}/{key}"
```

### Step 8: Build Localized HTML

1. Copy original HTML
2. Replace all image URLs with cloud storage URLs
3. Translate all visible text to target language
4. Update currency symbols
5. Add local font if needed (Google Fonts)
6. Update meta tags (lang, description, title)
7. Update footer (copyright, city name)

### Step 9: Deploy & Verify

```bash
# Deploy to Vercel
cd ~/Desktop/{brand}-{city}
npx vercel --yes --prod
```

1. Open the site in browser
2. Compare each section with the original
3. Fix any issues and redeploy

---

## Common Pitfalls & Fixes

| Problem | Cause | Fix |
|---------|-------|-----|
| Product looks different | Prompt too complex, AI lost focus | Shorten prompt, focus on "KEEP EXACTLY" the product |
| Text burned into image | AI added text | Add "Do NOT include ANY text" to prompt |
| Wrong pose | Too many constraints | Simplify to natural description |
| Model looks at camera when shouldn't | Default AI behavior | Explicitly say "does NOT look at camera" |
| Background too generic | Vague city description | Name specific neighborhoods (Omotesando, SoHo, Brera) |
| Freepik upscale fails | Wrong field name | Use `scale_factor: "2x"` (string), use `engine: "magnific_sharpy"` for Precision, read `data.generated[0]` (direct URL string) |
| Inconsistent face across images | No character reference | Generate a portrait first, use it as additional input for all images |
| Mannequin looks like CGI | Missing photorealism cues | Add "Shot on Hasselblad, real skin, pores, film grain, NOT CGI" |

---

## Environment Variables Required

```bash
export GEMINI_API_KEY="your-gemini-api-key"
export FREEPIK_API_KEY="your-freepik-api-key"
export R2_ENDPOINT="https://YOUR_ACCOUNT_ID.r2.cloudflarestorage.com"
export R2_ACCESS_KEY_ID="your-r2-access-key"
export R2_SECRET_ACCESS_KEY="your-r2-secret-key"
export R2_BUCKET_NAME="your-bucket"
export R2_PUBLIC_URL="https://your-r2-public-url.r2.dev"
```

---

## File Structure

```
~/Desktop/{brand}-{city}/
  index.html              # Main localized page
  original.html           # Original scraped HTML (reference)
  *.html                  # Product/subpages

~/generated_imgs/{brand}-{city}/
  references/             # Downloaded original images
  model_reference.png     # Character consistency portrait
  generated/              # AI-generated images (+ _best_N variants)
  upscaled/               # Upscaled versions
```

## Example Usage

User: "Localize envol-paris.com to Seoul"

The skill will:
1. Scrape envol-paris.com
2. Download all product/lifestyle images as references
3. Generate a character reference portrait for consistency
4. Generate Korean model versions in Seoul settings (best-of-3)
5. Let user select winners (or auto-select)
6. Upscale all winners with Magnific Precision
7. Upload to cloud storage
8. Build HTML in Korean with Korean fonts
9. Deploy to Vercel
10. Verify and iterate
