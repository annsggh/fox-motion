# Fox Motion — v3

Static bilingual browser studio designed for GitHub Pages. No installation, backend, database, API integration, token input, billing, or external script dependencies. All image processing in the 2D and 2.5D tabs is local.

## Local engines
- **2D animation:** original image deformation using triangle-mesh control vectors, boundaries and local pins. WebGL accelerated with Canvas2D fallback. Upload JPG/PNG/WebP; preview and export.
- **2.5D / 3D parallax:** reconstructs a textured 3D surface from a single image and grayscale depth map, projected by a movable perspective camera. Includes three camera motions and free drag view, depth strength, camera travel, manual near/far brush, imported/exported grayscale depth map, and local video export. The initial gradient map for user images is a geometric guess (not AI); the sample fox has a manually authored matching depth map. There is no reconstruction of hidden surfaces, full 3D mesh export or generative inference in this mode. WebGL acceleration is optional: the Canvas2D fallback projects and depth-sorts textured triangles with the same depth and camera equations, including on browsers without WebGL.
- Both use MediaRecorder to save MP4 when supported by the browser or WebM as a fallback. Keep the tab visible during export. Mobile browser capabilities and performance vary.

## Embedded AI studios (no API)
The AI tab lets the user choose and explicitly open the provider's original UI **inside a sandboxed iframe**: [Lightricks/LTX-2.5](https://huggingface.co/spaces/Lightricks/LTX-2.5), [Wan 2.2 14B Fast](https://huggingface.co/spaces/zerogpu-aoti/wan2-2-fp8da-aoti-faster), or [Microsoft TRELLIS.2](https://huggingface.co/spaces/microsoft/TRELLIS.2) for full 3D GLB. The iframe is not created until the user clicks Open generator. It is removed when changing provider, closing it, or leaving the AI tab. There are no API calls from Fox Motion, no token fields, no automatic uploads, no credential storage. Images selected in the embedded third-party UI are processed by that provider, not Fox Motion. Provider queues, sign-in or free GPU quotas may limit access. Use only free options; never upload confidential photos. External link is a troubleshooting fallback if an embedded provider doesn't load or sign-in fails. No framing/security bypass.

## Verification (2026-12-29)
- All three direct iframe origins returned HTTP 200 text/html and did not declare X-Frame-Options or Content-Security-Policy in the checked response. Embedded UI loading was tested locally in Chromium with standard browser/web security and TLS validation (trusted environment CA). No image submitted and no generative computation requested.
- No iframe/network requests to external domains before the explicit Open generator click, even when changing model. The iframe is removed on close.
- Chromium with WebGL explicitly disabled: Canvas2D depth rendering changed pixels, export succeeded through visible download control: H.264 MP4, 720×720, 40 decodable frames, 2.076 seconds, 287712 bytes. Browser frame rate may vary. 390px mobile viewport had no horizontal overflow; EN UI switched correctly.
- `node --check` all JS. Actual external model generation is **not tested**; provider quotas and availability remain uncertain.

## Deployment
Publish only index.html, style.css, app.js, depth.js, embed.js, demo.svg, demo-depth.svg and README.md. All relative paths work at any GitHub Pages project subdirectory.
