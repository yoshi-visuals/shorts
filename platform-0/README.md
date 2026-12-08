# PLATFORM 0

[![PLATFORM 0](ogp.jpg)](https://yoshi-visuals.github.io/shorts/platform-0/)

**Live demo: https://yoshi-visuals.github.io/shorts/platform-0/**

Part of **SHORTS** — all the shorts: https://yoshi-visuals.github.io/shorts/

A 60-second short about a split-flap departure board hanging over a late-night "Platform 0",
**rendered live in your browser** with Three.js / WebGL. It is not a recorded video, and
**no generative AI video was used**: every frame is drawn in real time.

## Controls

| Control | What it does |
| --- | --- |
| PLAY WITH SOUND / PLAY MUTED | Start the film from 0:00, with or without music |
| FINAL | The finished picture |
| CLAY | Plain shapes: no textures, no film lighting |
| WIRE | The 3D wireframe |
| SPLIT | Wireframe (or clay) on the left, final on the right. Drag the line with a mouse or finger; tap the left label to switch WIRE / CLAY |
| ORBIT | Free 360° camera, even while playing (drag to orbit, scroll or pinch to zoom). RESET returns to the film camera |
| Timeline | Drag to move through the film |
| SOUND / MUTED | Turn the music on or off |
| LITE / HIGH | Rendering quality. Phones start in LITE, computers in HIGH |
| ‹ SHORTS / GITHUB / REPOSITORY / X | Top bar links: back to the SHORTS top page, and GitHub / this repository / X (open in a new tab) |

Keyboard: Space play / pause, ← / → 2 s, 1–4 views, O orbit, M sound, S half speed.

## Requirements

- A current browser with WebGL 2 (Chrome, Safari, Edge, Firefox, mobile browsers and in-app browsers)
- The lettering is pre-baked into images, so it looks the same on every device
- No external servers or APIs: everything is in this folder

## Files

```
index.html          page, UI and social-preview tags
app.min.js          the whole demo in one minified file (includes three.js)
audio_cues.json     music timing data
assets/             lettering, station and lighting images (WebP), music (MP3)
ogp.jpg             social-preview image (1200 x 630)
vendor/three/       three.js LICENSE (MIT)
.nojekyll           lets GitHub Pages serve the files as they are
```

To try it locally, serve this folder with any static web server (for example `python3 -m http.server`).
Opening `index.html` directly from disk (file://) does not work.

## Credits

- PLATFORM 0 — Real-time Three.js Demo
- Music: Gemini
- 3D rendering: [three.js](https://threejs.org/), MIT License (see `vendor/three/LICENSE`)

## License

**All Rights Reserved.** The code, images and audio in this repository are published for viewing
and for trying the interactive demo on this page only. Redistribution, reposting, publishing modified
versions and commercial use are not permitted. three.js is included under its own MIT License.

---

## 日本語

**ライブデモ：https://yoshi-visuals.github.io/shorts/platform-0/**

**SHORTS トップ（作品一覧）：https://yoshi-visuals.github.io/shorts/**

深夜の「0番線」に吊られた反転フラップ式発車標の60秒の短編を、ブラウザの中で
Three.js / WebGL がその場で描いているリアルタイムデモです。録画した動画ではなく、動画生成AIも使っていません。

- **操作：** FINAL（完成）/ CLAY（質感なしの素の形）/ WIRE（ワイヤーフレーム）/ SPLIT（左右比較。線をドラッグ、左ラベルのタップで WIRE / CLAY 切替）/ ORBIT（360°カメラ。RESET で本編カメラへ）/ タイムライン / SOUND / LITE・HIGH（画質）
- **音楽：** Gemini
- **Three.js：** MIT License（`vendor/three/LICENSE`）
- **ご利用について：** All Rights Reserved。閲覧と、このページで試して楽しむためだけに公開しています。再配布・転載・改変しての再公開・商用利用はご遠慮ください。
