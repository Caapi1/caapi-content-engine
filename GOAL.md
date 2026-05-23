# Agent Goal

/goal Using the scripts in /content/scripts/ and brand images in 
/content/images/, generate 7 TikTok videos (30-60 seconds each) 
using Python and FFmpeg.

## Video Requirements
- Format: 1080x1920 (vertical, TikTok standard)
- Duration: 30-60 seconds each
- Style: Dark background (#0A0F0E), white caption text, clean sans-serif
- Each scene: 3-5 seconds, fade transitions between scenes
- Background: Use vault/graph images from /content/images/ with dark overlay (opacity 0.75)
- Captions: Animate in line by line, centered, large readable text
- End card: Caapi OS logo bottom-right + "caapios.com" or "r/ContextBuilders"

## Process
1. Read CONTEXT.md to understand the brand
2. Read each script file in /content/scripts/
3. Parse script into scenes (each line = one scene)
4. Generate video for each script using FFmpeg or MoviePy
5. Save to /output/ as video_01.mp4 through video_07.mp4
6. Create posting_schedule.md with captions + hashtags for each video

## Output
- /output/video_01.mp4 through video_07.mp4
- /output/posting_schedule.md
