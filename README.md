# Fox Motion

Static bilingual browser studio designed for GitHub Pages. No installation, backend, database, keys, billing or dependencies. Local mode uses original 2D triangle-mesh deformation with weighted control vectors, boundary anchors and local pins, not a neural model. Uploads JPG/PNG/WebP, previews a loop, and records the canvas through MediaRecorder to MP4 if browser supports it or WebM. The demo SVG is an original illustration. Local mode sends nothing off-device. Serve over HTTPS or local HTTP; browser recording capability varies by device. Keep the tab visible during export.

## Experimental neural mode
Official external Hugging Face Space [`Lightricks/LTX-2.5`](https://huggingface.co/spaces/Lightricks/LTX-2.5), REST API endpoint `/run` and parameter schema checked on 2026-12-29. The Space may return audio as well. A short job uses the visitor's anonymous or authenticated ZeroGPU quota. No guarantee of available CPU/GPU, queue length, free credits or model generation. A site cannot provide free unlimited GPU inference through GitHub Pages. No third-party scripts are loaded. The user must explicitly consent to uploading their selected image and prompt; image is resized/reencoded to remove metadata. Credential, when entered, lives only in memory and is cleared from the field before call; `X-HF-Authorization` is scoped to the official Space origin, and redirects are refused. Do not upload private materials. API may change; runtime schema validation prevents incompatible submission. No provider billing integration or retries. Stopping waiting does not promise server-side cancellation.

Primary references: [HF Spaces API](https://huggingface.co/docs/hub/spaces-api-endpoints), [HF Spaces agents/authentication](https://huggingface.co/docs/hub/spaces-agents), [Gradio JS Client](https://gradio.app/docs/js/js-client). An actual authenticated neural generation has **not** been verified; no credential and no GPU quota consumed in tests. API availability alone is not generation success.

## Verification (2026-12-29)
- `node --check app.js` passed.
- Browser tests in headless Chromium: opened local entry point; WebGL enabled; original and deformed pixel snapshots differ; uploaded a 360×480 PNG; placed one custom motion vector and one pin; switched RU/EN; 390px mobile viewport had no horizontal overflow.
- Exported a real MP4 through the visible download control: H.264, 720×720, 44 decodable video frames, 2.078 seconds, 321687 bytes (requested 2 sec). Browser/driver conditions may affect the frame rate and codec.
- Cloud endpoint metadata and GitHub Pages-origin CORS preflight answered; mocked (no GPU usage) complete upload → submit → SSE result flow worked, token field cleared and result link rendered. This is **not** a live neural inference test.
- Public GitHub Pages publication remains a separate deployment step; test that URL after publishing. Only these static source files are required.
