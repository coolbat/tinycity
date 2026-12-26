# TinyCity

Self-contained interactive miniature cities rendered with WebGL2 and GLSL.

## Included Dioramas
- [重庆 · 两江灯火](https://tinycity.pages.dev/riverlight/) — standalone native WebGL2 + GLSL. [Compare the same frame](https://tinycity.pages.dev/riverlight/compare) with the [original Three.js r180 build](https://tinycity.pages.dev/riverlight/three). The [pocket edition](https://tinycity.pages.dev/riverlight/pocket) uses the browser’s gzip DecompressionStream. The original Hongyadong route is preserved.
- `/chongqing/` — **Chongqing Hongyadong V2** (27.26M voxels, 19 landmarks, 8D mountain city, Jade HUD)
- `/cyber-penglai/` — **Cyber Penglai V2** (floating island, Mechanical Giant Turtle pedestal, Energy Shield Dome, Jade HUD)
- `/shanghai/` — **Shanghai in Box** (15.26M voxels, 33 landmarks)
- `/shanghai-jar/` — **Shanghai in a Bell Jar** (23.56M voxels, superellipse walnut pedestal & bell jar)
- [广州 · 珠江入画 V4](https://tinycity.pages.dev/guangzhou/) — native WebGL2 + GLSL (167,975 bytes). [Compare eight views and download both editions](https://tinycity.pages.dev/guangzhou/compare). The [pocket HTML](https://tinycity.pages.dev/guangzhou/pocket) is 79,937 bytes and requires BigInt and gzip DecompressionStream. The [original Three.js build](https://tinycity.pages.dev/guangzhou/three) is preserved unchanged. The comparison uses a separate Three.js build with fixed-frame support.

## Deployment
Static site deployed via GitHub → Cloudflare Pages Git integration (no build step required; output directory `.`).
