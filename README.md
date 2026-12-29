# Fox Motion — v2

Static bilingual browser studio designed for GitHub Pages. No installation, backend, database, keys, billing, token inputs, or external script dependencies. All processing in the 2D and 2.5D tabs is local.

## Local engines
- **2D animation:** original image deformation using triangle-mesh control vectors, boundaries and local pins. WebGL accelerated with Canvas2D fallback. Upload JPG/PNG/WebP; preview and export.
- **2.5D / 3D parallax:** reconstructs a textured 3D surface from a single image and grayscale depth map, projected by a movable perspective camera. Includes three camera motions and free drag view, depth strength, camera travel, manual near/far brush, imported/exported grayscale depth map, and local video export. The initial gradient map for user images is a geometric guess (not AI); the sample fox has a manually authored matching depth map. There is no reconstruction of hidden surfaces, full 3D mesh export or generative inference. A modern WebGL-capable browser is required for 2.5D.
- Both use MediaRecorder to save MP4 when supported by the browser or WebM as a fallback. Keep the tab visible during export. Mobile browser capabilities and performance vary.

## External links only
The AI generators tab links to the official external Hugging Face demos: [Lightricks/LTX-2.5](https://huggingface.co/spaces/Lightricks/LTX-2.5), [Wan 2.2 14B Fast](https://huggingface.co/spaces/zerogpu-aoti/wan2-2-fp8da-aoti-faster), and [Microsoft TRELLIS.2](https://huggingface.co/spaces/microsoft/TRELLIS.2) for full 3D GLB. There are **no API calls, tokens, automatic uploads, or neural generation inside Fox Motion**. Opening an external link does not share the selected image or prompt. Free GPU quotas, queue availability, or registration requirements belong to the providers. Do not upload confidential images. Actual external inference was not tested.

## Deployment
Publish only index.html, style.css, app.js, depth.js, demo.svg, demo-depth.svg and README.md. All relative paths work at any GitHub Pages project subdirectory.
