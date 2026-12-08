BMAN MP3 — personal browser-based converter

HOW TO RUN
1. Extract BMAN_MP3.zip.
2. Open a terminal/command prompt in the extracted folder.
3. Run: python -m http.server 8000
4. On the same device, open http://localhost:8000
5. Add audio/video files and choose Convert to MP3.

The first conversion downloads the FFmpeg WebAssembly engine from jsDelivr, so an internet connection is required initially. Conversion then happens in the browser; media files are not uploaded to a conversion service.

IMPORTANT LIMITATIONS
- This is a personal local website, not yet hosted online.
- It converts files you own or are authorized to convert.
- YouTube watch URLs are not supported as direct downloads. Use a platform/rights-holder-authorized export or direct media URL where permitted.
- Direct media URLs only work when the remote host allows browser CORS access.
- 320 kbps is an encoding bitrate, not a way to recover detail absent from the source.
- Large videos may need substantial RAM and processing time.
