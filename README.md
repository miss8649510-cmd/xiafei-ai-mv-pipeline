# 夏霏 Xia Fei — AI Music-Video Pipeline on the xAI API

Project page: **https://miss8649510-cmd.github.io/xiafei-ai-mv-pipeline/**

Bilingual (English / 繁體中文) overview of how the virtual singer 夏霏 Xia Fei's AI music videos are made:

- Motion clips from the xAI API: **grok-imagine-video 1.5** and **1.5-lite**, with a locked camera and first/last-frame pinning for character shots.
- **LoRA** face consistency, checked against a nine-panel reference sheet with a face-match scoring script.
- **InfiniteTalk** lip-sync for frontal singing close-ups, driven by the isolated vocal stem.
- **FFmpeg** assembly on a 25 fps timeline, with per-shot measured lip-sync offsets within ±1 frame.

Links
- YouTube channel: https://www.youtube.com/@xiafeimusic
- Song 1 official MV 〈草莓牛奶還甜著〉: https://www.youtube.com/watch?v=MfpS3HMKtMM

---

以 xAI API 的 Grok Imagine Video 為核心的 AI MV 製作流程介紹，內容為中英雙語，詳見上方專案頁。
