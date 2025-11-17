# Apple Fonts Setup Guide

## Fonts to Download

Download these fonts from https://developer.apple.com/fonts/:

1. **SF Pro** (for body text and UI)
2. **SF Mono** (for code blocks)
3. **New York** (optional, for serif reading sections)

## Required Font Files

After installing the DMG files, copy these specific font files to this `fonts/` directory:

### SF Pro (Required)
- `SF-Pro.ttf` (or `SF-Pro-Regular.ttf`) - Regular weight (400)
- `SF-Pro-Semibold.ttf` - Semibold weight (600)
- `SF-Pro-Bold.ttf` - Bold weight (700)

### SF Mono (Required for code)
- `SF-Mono-Regular.otf` - Regular weight (400)
- `SF-Mono-Semibold.otf` - Semibold weight (600)

### New York (Optional)
- `NewYork.ttf` (or `NewYork-Regular.ttf`) - Regular weight (400)
- `NewYork-Semibold.ttf` - Semibold weight (600)

## Where to Find Font Files

After installing the fonts from the DMG:
- macOS: `/Library/Fonts/` or `~/Library/Fonts/`
- Look for files starting with `SF-Pro`, `SF-Mono`, or `NewYork`

## File Naming

The exact file names might vary slightly depending on the version. Common variations:
- `SF-Pro-Text-Regular.ttf` or `SFProText-Regular.ttf`
- `SF-Mono-Regular.otf` (OTF format also works)

If the exact names don't match, just rename the files to match the names in `styles.css`, or update the `styles.css` @font-face declarations to match the actual file names.

## Testing

After copying the fonts, render a page to test:
```bash
quarto render 1_summary.qmd
```

Check the browser's DevTools (Inspect > Network tab) to verify the fonts are loading correctly.
