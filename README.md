# AI Image Studio

A responsive, static AI image-generation interface designed for GitHub Pages.

## Free image engine

The app uses Pollinations' Classic free image endpoint:
https://image.pollinations.ai/prompt/{prompt}

The anonymous endpoint may work without an API key, but availability, access rules, and rate limits are controlled by the provider and can change. Generation is not guaranteed to be unlimited or always free.

Provider information:
- https://github.com/pollinations/pollinations
- https://enter.pollinations.ai/help

## Publish on GitHub Pages

1. Open Settings → Pages.
2. Under Build and deployment, choose Deploy from a branch.
3. Select branch main and folder /(root), then Save.
4. Wait for GitHub Pages to publish.

## Features

- Prompt-based image generation
- Six visual style presets
- Aspect ratios: 1:1, 16:9, 9:16, 4:5 and 3:2
- Lighting / mood controls and negative prompt
- Local prompt enhancer
- Browser-local recent history
- Open and download generated images
- Responsive mobile and desktop layout

## Important limitations

- This is a static front-end; GitHub Pages does not run a private backend.
- Free image generation is provided by a third party and is subject to its rules, limits, and uptime.
- Saved history is stored only in the current browser/device.
- Never put secret API keys in a public repository.