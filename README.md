# Site Localizer — Claude Code Skill

A Claude Code skill that clones any e-commerce website and localizes it to any city in the world using AI-generated images. Same products, same poses, different models and backgrounds — deployed in ~10 minutes.

## What It Does

Give it a website URL and a target city. It will:

1. **Scrape** the original site (HTML + images)
2. **Generate** localized images with AI (Gemini image-to-image) — same products, poses, and compositions but with locally-relevant models and city backgrounds
3. **Upscale** all images to 4K with Freepik Magnific Precision
4. **Upload** to cloud storage (Cloudflare R2 / any S3-compatible)
5. **Build** a pixel-perfect localized HTML clone
6. **Deploy** to Vercel in one command

## Demo

Built live with this skill:

| Site | Description | Link |
|------|-------------|------|
| ENVOL Tokyo | Japanese model, Tokyo backgrounds | [envol-tokyo.vercel.app](https://envol-tokyo.vercel.app) |
| ENVOL Rio | Brazilian model, Rio backgrounds | [envol-rio.vercel.app](https://envol-rio.vercel.app) |
| ENVOL Lune | Astronaut on the Moon (concept) | [envol-lune.vercel.app](https://envol-lune.vercel.app) |

Original site: [envol-paris.com](https://envol-paris.com)

## Installation

1. Copy the `SKILL.md` file to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/site-localizer
cp SKILL.md ~/.claude/skills/site-localizer/
```

2. Set up environment variables:

```bash
export GEMINI_API_KEY="your-gemini-api-key"
export FREEPIK_API_KEY="your-freepik-api-key"
export R2_ENDPOINT="https://YOUR_ACCOUNT_ID.r2.cloudflarestorage.com"
export R2_ACCESS_KEY_ID="your-r2-access-key"
export R2_SECRET_ACCESS_KEY="your-r2-secret-key"
export R2_BUCKET_NAME="your-bucket"
export R2_PUBLIC_URL="https://your-r2-public-url.r2.dev"
```

3. Install Python dependencies:

```bash
pip install google-genai boto3 requests
```

4. Install Vercel CLI:

```bash
npm i -g vercel
```

## Usage

In Claude Code, just say:

```
Localize envol-paris.com to Tokyo
```

Or any variation:
- "Clone this site for Seoul"
- "Adapt envol-paris.com for Rio de Janeiro"
- "Localize this to Dubai"

## Pre-configured Cities

Tokyo, New York, Milan, Seoul, London, Dubai, Mumbai, Rio de Janeiro — with appropriate model descriptions, architecture styles, cultural elements, currencies, and fonts for each.

You can also use **any city or concept** (e.g., "the Moon") — Claude will adapt.

## Key Techniques

- **Image-to-Image**: The original photo is sent as reference input, so the AI reproduces the exact same pose, product, and composition
- **Best-of-3**: Generates 3 variants per image, picks the best one
- **Character Consistency**: Generates a reference portrait first, uses it for all subsequent images
- **Magnific Precision**: Uses `magnific_sharpy` engine for sharp, detailed upscaling

## Requirements

- [Claude Code](https://claude.ai/claude-code) (CLI or desktop app)
- Google Gemini API key (for image generation)
- Freepik API key (for upscaling)
- Cloudflare R2 or any S3-compatible storage (for image hosting)
- Vercel account (for deployment)

## Cost

~$3 per localized site (API calls for ~13 images + upscaling).

## License

MIT
