# RESONANCE

[![RESONANCE](ogp.jpg)](https://yoshi-visuals.github.io/shorts/resonance/)

**[Live demo](https://yoshi-visuals.github.io/shorts/resonance/) · [SHORTS home](https://yoshi-visuals.github.io/shorts/)**

A 38-second short where a resonating plate drives a 3D fluid simulation and up to one million pigment grains,
**rendered live in your browser** with Three.js / WebGPU at 960 × 540 (LITE) or 1920 × 1080 (HIGH). It is not a recorded video, and
**no generative AI video was used**: every frame is drawn in real time.

## Controls

| Control | What it does |
| --- | --- |
| PLAY WITH SOUND / PLAY MUTED | Start the film from 0:00, with or without music (unlocks once the initial simulation is ready) |
| FINAL | The finished picture |
| CLAY | Plain matte plaster shading: no pigment color |
| WIRE | The 3D wireframe of the plate, fluid grid, and particles |
| SPLIT | Wireframe (or clay) on the left, final on the right. Drag the line with a mouse or finger; tap the left label to switch WIRE / CLAY |
| ORBIT | Free 360° camera, even while playing (drag to orbit, scroll or pinch to zoom). RESET returns to the film camera |
| Timeline | Drag to move through the film |
| SOUND / MUTED | Turn the music on or off |
| LITE / HIGH | Switch between LITE (960 × 540, 350,000 grains, default on mobile and in small windows) and HIGH (1920 × 1080, 1,000,000 grains, default in larger desktop windows) |
| ‹ SHORTS / GITHUB / REPOSITORY / X | Open the SHORTS home, the creator's GitHub profile, the RESONANCE repository folder, or the creator's X profile |

Keyboard: Space play / pause, ← / → 2 s, 1–4 views, O orbit, M sound, S half speed.

## Requirements

- A current browser with WebGPU support (Chrome, Safari, Edge, Firefox)
- A desktop or laptop with a capable GPU is recommended for the 1080p, one-million-grain real-time simulation
- No external servers or APIs: everything is in this folder

## Files

```
index.html          page, UI and social-preview tags
app.min.js          the whole demo in one minified file (includes three.js)
audio_cues.json     music timing data
assets/             music (MP3)
ogp.jpg             social-preview image (1200 x 630)
vendor/three/       three.js LICENSE (MIT)
.nojekyll           lets GitHub Pages serve the files as they are
```

To try it locally, serve this folder with any static web server (for example `python3 -m http.server`).
Opening `index.html` directly from disk (file://) does not work.

## Credits

- RESONANCE — Real-time Three.js / WebGPU Demo
- Music: Gemini
- 3D rendering: [three.js](https://threejs.org/), MIT License (see `vendor/three/LICENSE`)

## License

**All Rights Reserved.** The code, images and audio in this repository are published for viewing
and for trying the interactive demo on this page only. Redistribution, reposting, publishing modified
versions and commercial use are not permitted. three.js is included under its own MIT License.

---

## 日本語

**[ライブデモ](https://yoshi-visuals.github.io/shorts/resonance/) · [SHORTS トップ](https://yoshi-visuals.github.io/shorts/)**

共鳴盤の上で3D流体と最大100万粒の色粉が躍動する約38秒の短編を、ブラウザの中で
Three.js / WebGPU がその場で描いているリアルタイムデモです。描画解像度は LITE で960 × 540、HIGH で1920 × 1080です。録画した動画ではなく、動画生成AIも使っていません。

- **操作：** FINAL（完成）/ CLAY（顔料の色を抜いたマットな石膏調）/ WIRE（円盤のメッシュ線・流体格子・粒のワイヤー可視化）/ SPLIT（左右比較。線をドラッグ、左ラベルのタップで WIRE / CLAY 切替）/ ORBIT（360°カメラ。RESET で本編カメラへ）/ タイムライン / SOUND
- **LITE / HIGH：** LITE（960 × 540・35万粒、モバイルや小さなウィンドウでの初期値）と HIGH（1920 × 1080・100万粒、広い PC ウィンドウでの初期値）を切り替えられます。
- **上部バー：** ‹ SHORTS（SHORTS トップ）/ GITHUB（作者プロフィール）/ REPOSITORY（RESONANCE の公開フォルダ）/ X（作者プロフィール）
- **動作環境：** WebGPU 対応の最新ブラウザ必須（1080p・100万粒のリアルタイム計算のため PC 推奨。初期計算の完了後に再生ボタンが表示されます）
- **音楽：** Gemini
- **Three.js：** MIT License（`vendor/three/LICENSE`）
- **ご利用について：** All Rights Reserved。閲覧と、このページで試して楽しむためだけに公開しています。再配布・転載・改変しての再公開・商用利用はご遠慮ください。
