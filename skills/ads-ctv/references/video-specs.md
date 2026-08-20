# MNTN CTV Video & Multi-Touch Creative Specifications

## Video (CTV) Specifications

### EXACT Requirements (Non-Negotiable)

| Specification | Requirement |
|---------------|-------------|
| **Resolution** | 1920×1080p minimum (16:9 aspect ratio REQUIRED) |
| **Duration** | Exactly 15 seconds OR exactly 30 seconds (no 6s, no 45s) |
| **File Format** | .mp4 or .mov only |
| **File Size** | Maximum 4GB |
| **Frame Rate** | Constant: 23.98 fps, 25 fps, or 29.97 fps only (NO variable frame rate) |
| **Bitrate** | 15–30 MBPS |
| **Video Codec** | H.264 |
| **Audio Codec** | AAC |
| **Audio** | REQUIRED (never silent); stereo or mono acceptable |

### Common Rejection Reasons & How to Avoid

| Issue | Cause | Prevention |
|-------|-------|-----------|
| **Broken frames** | Corrupted video data during export | Re-export from original project file, use stable codec settings |
| **Missing audio** | Silent video or audio track muted | Layer audio track (voiceover or music), verify audio levels >-20dB |
| **Variable frame rate** | Mixed fps during editing or transitions | Set export profile to constant 29.97fps, force frame rate in export settings |
| **Wrong duration** | 16s, 29s, or 45s submitted | Re-trim to exactly 15s or 30s (count frames or use timeline seconds readout) |
| **Bitrate out of range** | VBR (variable) encoding or incorrect target | Use CBR (constant) encoding, set target to 20-22 MBPS |
| **Low resolution** | 1280×720 or lower | Render at 1920×1080 minimum, use "match sequence" settings |
| **Audio desync** | Audio/video out of sync | Re-sync in timeline, export with sync enabled |

### Export Settings (Adobe Premiere / Final Cut Pro)

#### Adobe Premiere Pro Export

1. **File** → **Export** → **Media**
2. **Format**: QuickTime (.mov) or MPEG-4 (.mp4)
3. **Video**:
   - Codec: H.264
   - Frame rate: 29.97 fps (force constant)
   - Resolution: 1920 × 1080
   - Bit depth: 8-bit
4. **Audio**:
   - Codec: AAC
   - Sample rate: 48 kHz
   - Channels: Stereo
   - Bitrate: 128 kbps minimum
5. **Bitrate Settings**:
   - Use VBR 2 Pass
   - Target Bitrate: 20 MBPS
   - Maximum Bitrate: 25 MBPS

#### Final Cut Pro Export

1. **File** → **Share** → **Master File**
2. **Video Codec**: H.264
3. **Resolution**: 1920 × 1080 (ProRes 422 → transcode to H.264)
4. **Frame Rate**: 29.97 fps
5. **Bitrate**: 20-22 MBPS (custom bitrate dropdown)
6. **Audio**: AAC, 48 kHz stereo
7. Click **Save** and wait for render

### Creative Development Checklist

- [ ] **Aspect ratio** verified 16:9 (measure width ÷ height = 1.77)
- [ ] **Duration** confirmed exact 15s or 30s (timeline scrubber, frame count, or stopwatch)
- [ ] **Codec correct** H.264 video + AAC audio (verify in MediaInfo or Handbrake)
- [ ] **Frame rate constant** 29.97 fps (no mixed rates, no variable VFR)
- [ ] **Audio present** and audible (levels visible on waveform, >-20dB)
- [ ] **File size** under 4GB (check Finder/Windows file properties)
- [ ] **Color space** broadcast-safe (no extreme blacks/whites, 16-235 range)
- [ ] **Logo placement** 10% of screen, top-right or bottom-right corner
- [ ] **CTA visible** in final 3-5 seconds (text overlay or voiceover)
- [ ] **Branding consistent** with company guidelines (fonts, colors, logo)

---

## Multi-Touch Creative Specifications (Display Ads)

### When to Use Multi-Touch

**Activation Rule**: Decide at campaign creation in MNTN dashboard — immutable after launch

**Benefits**:
- Expands reach beyond CTV viewers to households with non-Smart-TV devices
- Serves display ads across desktop, mobile, tablet when household browses web
- Improves conversion by reinforcing message across devices

**Tradeoff**: Slightly lower CPM on video (shared budget), but higher total conversions

### Display Ad Specifications

| Specification | Requirement |
|---------------|-------------|
| **File Format** | .jpg, .png (static), .gif (animated, max 30KB) |
| **File Size** | Maximum 200KB per ad |
| **Dimensions** | 300×250, 728×90, 160×600, 320×50, 970×250, 320×480 (see sizes below) |
| **Color Space** | RGB, 72 DPI minimum |
| **Animation** | If GIF, max 15 loops, 100ms frame delay minimum |
| **Text** | Sans-serif font, minimum 12pt, high contrast on background |
| **Branding** | Logo required in corner, minimum 5% of ad space |

### Recommended Display Ad Sizes (6-Ad Stack)

**Tier 1: Foundation Sizes** (3 required minimum)
1. **300×250 (Medium Rectangle)**
   - Most common, highest click-through rate
   - Placement: Sidebar, content rectangle, recommended ad blocks
   - Essential for desktop engagement

2. **728×90 (Leaderboard)**
   - High visibility, top-of-page placement
   - Typical click-through: 0.5-1.2%
   - Desktop-centric

3. **160×600 (Wide Skyscraper)**
   - Sidebar premium placement
   - Tall, high-impact for engagement

**Tier 2: Expansion Sizes** (add for scale)
4. **970×250 (Billboard)**
   - Large desktop display, premium placement
   - High-impact brand awareness
   - Recommended for brand-awareness campaigns

5. **320×50 (Mobile Banner)**
   - Mobile-first placement, top or bottom
   - Critical for mobile reach

6. **320×480 (Mobile Interstitial)**
   - Full-width mobile, high engagement
   - Use cautiously (can be intrusive)

### Multi-Touch Ad Sizes Comparison

| Size | Use Case | Typical CTR | Desktop/Mobile |
|------|----------|-----------|-----------------|
| 300×250 | Standard engagement | 0.8-1.2% | Both |
| 728×90 | Awareness, top anchor | 0.3-0.8% | Desktop |
| 970×250 | Premium placement | 0.6-1.0% | Desktop |
| 160×600 | Sidebar engagement | 0.7-1.1% | Desktop |
| 320×50 | Mobile banner | 0.2-0.5% | Mobile |
| 320×480 | Mobile full-width | 1.5-2.5% | Mobile |

### Design Guidelines

**Visual Hierarchy**
1. Headline (largest, 20-30pt, high-contrast color)
2. Subheading (12-18pt, supporting message)
3. Call-to-action button (color contrast ratio ≥4.5:1 WCAG AA)
4. Logo (5-10% of space, corner placement)
5. Background (subtle texture or solid color, avoid busy patterns)

**Color & Typography**
- Brand colors primary, avoid neon/harsh colors
- Font family: Roboto, Helvetica, or sans-serif (readable at small sizes)
- CTA button: Contrasting color (e.g., white text on brand primary color)
- Avoid: Text shadows, hard-to-read fonts, white text on light backgrounds

**Responsive Design**
- 300×250 → 728×90: Horizontal expansion, not vertical stack
- Mobile (320 wide): Single column, readable at phone size
- Test rendering at actual size (not zoomed)

### GIF Animation Guidelines (If Using)

**Specs**
- Looping: 3-5 repeats maximum (not infinite)
- Frame delay: 100-200ms (readable speed, not seizure-inducing)
- File size: Under 30KB (GIF compression)
- Animation: Simple fade, slide, or pulse (avoid flashing)

**Best Practices**
- Keep first frame static (branding visible immediately)
- Animate CTA button or main visual element
- Avoid: Fast flashing, strobing, rapid color changes
- Test: Full-screen play on phone and desktop

### File Naming Convention

Suggested naming for easy tracking in MNTN dashboard:

```
[Brand]-[Size]-[Variant].[extension]
Acme-300x250-V1.jpg
Acme-728x90-V2.gif
Acme-320x50-V3.png
```

### Quality Checklist for Multi-Touch Creative

- [ ] **File size** under 200KB each (GIF max 30KB)
- [ ] **Dimensions** exact match (300×250 is 300 pixels wide, 250 tall)
- [ ] **Format correct** .jpg, .png, or .gif only
- [ ] **Logo visible** and readable at small size
- [ ] **CTA clear** and actionable (button text or link color distinct)
- [ ] **Text readable** at actual size (test on mobile device)
- [ ] **Color contrast** WCAG AA compliant (4.5:1 ratio)
- [ ] **Animation smooth** (if GIF, not jarring or seizure-inducing)
- [ ] **Brand consistent** across all 6 sizes (same colors, fonts, logo placement)
- [ ] **No transparency issues** (background renders correctly on various backgrounds)

---

## Video Production Timeline & Budget

### Production Timeline (In-House)

| Phase | Duration | Deliverable |
|-------|----------|-------------|
| **Concept & Script** | 3-5 days | Storyboard, voiceover script |
| **Shoot/Footage Gather** | 2-7 days | Raw video, stock footage gathered |
| **Edit & Effects** | 5-10 days | Color grade, effects, audio mix |
| **Export & QA** | 1-2 days | Final files (15s + 30s variants) |
| **MNTN Review** | 1-2 days | Creative approval from platform |
| **Total** | **12-27 days** | Ready to launch |

### Production Timeline (Agency)

| Phase | Duration | Deliverable |
|-------|----------|-------------|
| **Kickoff & Script** | 3-5 days | Approved script, shot list |
| **Shoot** | 1-3 days | Raw footage (professional crew) |
| **Edit, Color, Sound** | 10-15 days | Finished video, multiple formats |
| **Client Review** | 2-3 days | Revision rounds |
| **Final Export & Delivery** | 1-2 days | Final files (15s + 30s) |
| **MNTN Review** | 1-2 days | Creative approval |
| **Total** | **18-30 days** | Ready to launch |

### Budget Ranges (2026)

**In-House Production**
- Simple voiceover + stock footage: $500-1,500
- Product demo video: $1,000-3,000
- Full-shoot production: $3,000-8,000

**Agency Production**
- Simple spot (voiceover, stock): $2,500-5,000
- Mid-tier shoot (small crew, 1 location): $5,000-12,000
- Premium production (full crew, multiple locations, color grade): $12,000-30,000

---

## Common Video Formats & Codecs Reference

### Quick Format Guide

| Format | Container | Video Codec | Audio Codec | Typical Use |
|--------|-----------|-----------|-----------|------------|
| MP4 | MPEG-4 | H.264 | AAC | **Web streaming, MNTN delivery** |
| MOV | QuickTime | H.264, ProRes | AAC, PCM | **Post-production, editing** |
| MXF | Material Exchange Format | DNxHD | PCM | Broadcast archival (NOT for MNTN) |
| WebM | WebM container | VP9 | Opus | Web browsers (NOT for MNTN) |
| AV1 | Various containers | AV1 | AAC | Next-gen (NOT currently for MNTN) |

**MNTN accepts**: MP4 or MOV with H.264 + AAC only

---

## Tools for Video Validation

### Free Tools to Check Your Video File

1. **MediaInfo** (Windows, Mac, Linux)
   - Download: https://mediaarea.net/en/MediaInfo
   - Check: Frame rate, resolution, codec, bitrate
   - Run: Open file, inspect specs

2. **FFprobe** (Command-line)
   ```bash
   ffprobe -v error -show_format -show_streams your_video.mp4
   ```
   - Shows: All codec details, bitrate, duration, frame rate

3. **Handbrake** (Free encoder, Windows/Mac/Linux)
   - Verify input specs
   - Re-encode if specs out of range
   - Output: H.264 MP4 with custom bitrate

4. **DaVinci Resolve** (Free version)
   - Non-linear editor
   - Verify frame rate, resolution, codec
   - Re-export corrected file

### Online Checkers (Browser-Based)
- https://video.online-convert.com/ — Upload video, inspect specs
- https://www.fotoforensics.com/ — Analyze frame rate and duration

---

## Troubleshooting: "Creative Rejected"

### Step-by-Step Diagnosis

1. **Check email** from MNTN support — specific rejection reason stated
2. **Verify file exists** and not corrupted — try opening in media player
3. **Inspect with MediaInfo** or FFprobe:
   - Frame rate: Confirm constant 23.98, 25, or 29.97 (not 30)
   - Resolution: 1920×1080 exactly
   - Codecs: H.264 video, AAC audio
4. **Audio check** — Waveform visible? Volume >-20dB?
5. **Duration check** — Use timeline or frame counter: 15s (450 frames @ 29.97) or 30s (900 frames)
6. **Re-upload** corrected file and wait 24-48 hours

### Common Rejection Messages

| Error Message | Likely Cause | Fix |
|---------------|-------------|-----|
| "Invalid video codec" | VP9, AV1, or other non-H.264 | Re-encode to H.264 in Handbrake or Premiere |
| "Audio missing or too quiet" | No audio track, muted, or low volume | Add voiceover/music, boost to -18dB |
| "Frame rate not supported" | 30fps, 60fps, or variable | Force to 29.97fps constant in export settings |
| "Resolution too low" | 1280×720 or less | Re-render at 1920×1080 |
| "Duration incorrect" | 6s, 16s, 29s, 45s submitted | Trim to exactly 15s or 30s |
| "File too large" | Over 4GB | Use bitrate reduction (15-20 MBPS) or re-encode |

---

## Refresh & Rotation Strategy

### Evergreen Campaigns (Ongoing, No End Date)

**Refresh Schedule**
- Creative rotation: Every 2-3 months
- Reason: Ad fatigue from repeated household exposure
- Impact: CTR declines 10-20% after 8+ weeks on same creative

**Rotation Method**
1. Create 2-3 video variants (different hook, CTA, visuals)
2. Month 1-2: Creative A dominates (70% rotation)
3. Week 8: Pause Creative A, launch Creative B (70% rotation)
4. Repeat monthly

### Seasonal Campaigns (Limited Duration)

**Refresh Schedule**
- Creative rotation: Every 10-20 days
- Reason: Shorter window requires fresh hooks to maintain engagement
- Example: Holiday campaign (Nov-Dec), quarterly product launch

**Rotation Timing**
- Days 1-10: Creative A (fresh messaging)
- Days 11-20: Creative B (refresh, new angle)
- Days 21+: Creative C (final push, urgency messaging)

### A/B Test Creative (Side-by-Side)

**Setup**
- Campaign A: Creative V1 (video + multi-touch)
- Campaign B: Creative V2 (different video, same multi-touch)
- Same audience, location, budget
- Run parallel for 14 days minimum

**Measurement**
- KPI: CPA (cost per acquisition)
- Success: V2 CPA < V1 CPA by >15%
- Decision: Winner scales (increase budget), loser pauses

**Sample Size**
- Minimum conversions: 100 per variant (calculate: budget ÷ projected CPA)
- Test duration: 2 weeks typical (allows for 70+ conversions per creative)

---

## Appendix: Video Specs Cheat Sheet (One-Page)

```
MNTN CTV VIDEO — EXACT SPECS

Resolution:      1920×1080p (16:9 aspect ratio)
Duration:        15s OR 30s exactly
File:            .mp4 or .mov
Max Size:        4GB
Frame Rate:      23.98 / 25 / 29.97 fps (constant, not variable)
Bitrate:         15-30 MBPS
Video Codec:     H.264
Audio Codec:     AAC
Audio:           Required (never silent)

EXPORT SETTINGS (ADOBE PREMIERE)
Format:          QuickTime or MPEG-4
Codec:           H.264
Frame Rate:      29.97 fps (force constant)
Bitrate:         20 MBPS target, 25 MBPS max (VBR 2 Pass)
Audio:           AAC, 48kHz, Stereo, 128kbps

MULTI-TOUCH DISPLAY ADS — EXACT SPECS

Formats:         .jpg, .png, .gif
Max Size:        200KB (GIF max 30KB)
Sizes:           300×250, 728×90, 160×600, 320×50, 970×250, 320×480
Color Space:     RGB, 72 DPI minimum
Animation:       If GIF, max 5 loops, 100ms frame delay

REQUIRED SIZES (Minimum 3)
1. 300×250 (Medium Rectangle)
2. 728×90 (Leaderboard)
3. 160×600 (Wide Skyscraper)

RECOMMENDED FULL STACK (6 sizes)
+ 970×250 (Billboard)
+ 320×50 (Mobile Banner)
+ 320×480 (Mobile Interstitial)
```
