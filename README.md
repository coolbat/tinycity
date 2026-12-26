# TinyCity

Self-contained interactive miniature cities rendered with WebGL2 and GLSL.

## 微城游记 · Fifteen cities

[Open the illustrated atlas](https://tinycity.pages.dev/atlas/) or [download all fifteen cities for offline viewing](https://tinycity.pages.dev/atlas/tinycity-15.zip). Each city is an independent native WebGL2 page with embedded GLSL, four landmarks and 21 cameras. Landmarks, waterways and transit routes are artistic interpretations. The gallery also offers SHA-256 checked individual HTML downloads.

| City | Landmarks | Standalone HTML (bytes) |
| --- | --- | ---: |
| [北京 · 金瓦映丹宸](https://tinycity.pages.dev/beijing/) | 天坛 · 祈年殿、太和殿、佛香阁、央视总部 | 184871 |
| [西安 · 长安灯市](https://tinycity.pages.dev/xian/) | 大雁塔、西安钟楼、永宁门、紫云楼 | 182889 |
| [南京 · 秦淮灯影](https://tinycity.pages.dev/nanjing/) | 紫峰大厦、阅江楼、大报恩寺塔、中华门 | 182459 |
| [苏州 · 姑苏听雨](https://tinycity.pages.dev/suzhou/) | 虎丘塔、东方之门、荷风四面亭、普明宝塔 | 181685 |
| [杭州 · 西湖晚钟](https://tinycity.pages.dev/hangzhou/) | 雷峰塔、保俶塔、三潭印月、日月同辉 | 180599 |
| [成都 · 锦江茶事](https://tinycity.pages.dev/chengdu/) | 天府熊猫塔、安顺廊桥、金融城双子塔、望江楼 · 崇丽阁 | 182516 |
| [武汉 · 江汉飞虹](https://tinycity.pages.dev/wuhan/) | 黄鹤楼、武汉绿地中心、江汉关、晴川阁 | 185275 |
| [深圳 · 湾区星海](https://tinycity.pages.dev/shenzhen/) | 平安金融中心、京基一百、春笋、市民中心 | 178485 |
| [香港 · 维港霓虹](https://tinycity.pages.dev/hongkong/) | 中银大厦、国际金融中心二期、汇丰总行、香港会展中心 | 182437 |
| [青岛 · 红瓦帆影](https://tinycity.pages.dev/qingdao/) | 五月的风、栈桥 · 回澜阁、圣弥厄尔教堂、信号山 | 180662 |
| [东京 · 隅田暮樱](https://tinycity.pages.dev/tokyo/) | 东京塔、东京晴空塔、浅草寺 · 雷门、东京都厅 | 180957 |
| [巴黎 · 塞纳金梦](https://tinycity.pages.dev/paris/) | 埃菲尔铁塔、凯旋门、巴黎圣母院、卢浮宫金字塔 | 183314 |
| [伦敦 · 泰晤士来信](https://tinycity.pages.dev/london/) | 伊丽莎白塔、伦敦眼、圣保罗大教堂、碎片大厦 | 179592 |
| [纽约 · 哈德逊微光](https://tinycity.pages.dev/newyork/) | 帝国大厦、自由女神像、克莱斯勒大厦、世贸一号楼 | 180416 |
| [悉尼 · 白帆入港](https://tinycity.pages.dev/sydney/) | 悉尼歌剧院、悉尼塔、维多利亚女王大厦、圣玛丽大教堂 | 180898 |

## Original dioramas
- [重庆 · 两江灯火](https://tinycity.pages.dev/riverlight/) — standalone native WebGL2 + GLSL. [Compare the same frame](https://tinycity.pages.dev/riverlight/compare) with the [original Three.js r180 build](https://tinycity.pages.dev/riverlight/three). The [pocket edition](https://tinycity.pages.dev/riverlight/pocket) uses the browser’s gzip DecompressionStream. The original Hongyadong route is preserved.
- `/chongqing/` — **Chongqing Hongyadong V2** (27.26M voxels, 19 landmarks, 8D mountain city, Jade HUD)
- `/cyber-penglai/` — **Cyber Penglai V2** (floating island, Mechanical Giant Turtle pedestal, Energy Shield Dome, Jade HUD)
- `/shanghai/` — **Shanghai in Box** (15.26M voxels, 33 landmarks)
- `/shanghai-jar/` — **Shanghai in a Bell Jar** (23.56M voxels, superellipse walnut pedestal & bell jar)
- [广州 · 珠江入画 V4](https://tinycity.pages.dev/guangzhou/) — native WebGL2 + GLSL (167,975 bytes). [Compare eight views and download both editions](https://tinycity.pages.dev/guangzhou/compare). The [pocket HTML](https://tinycity.pages.dev/guangzhou/pocket) is 79,937 bytes and requires BigInt and gzip DecompressionStream. The [original Three.js build](https://tinycity.pages.dev/guangzhou/three) is preserved unchanged. The comparison uses a separate Three.js build with fixed-frame support.

## Deployment
Static site deployed via GitHub → Cloudflare Pages Git integration (no build step required; output directory `.`).
