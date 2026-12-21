# 3D Publisher Studio — MVP scaffold

A Next.js starter for preparing 3D asset listing drafts for CGTrader and Fab Publisher. The dashboard supports project creation, multi-file uploads, listing draft generation, prompt-pack preparation for ChatGPT ImageGen, and JSON package export.

## ChatGPT ImageGen (no separate API key)
1. Create a product project and upload its 3D files.
2. Click **Prepare ChatGPT images**.
3. Download the six-prompt text file or copy prompts individually.
4. Open ChatGPT using the provided link.
5. Attach a genuine screenshot/render of the actual 3D model to each prompt and generate the image in ChatGPT.
6. Save the generated images locally. Upload them to the project when the image-upload workflow is added, or add them to the exported package manually.

The dashboard does not call the OpenAI Images API. ChatGPT ImageGen is used interactively in ChatGPT, subject to the user's ChatGPT plan and usage limits. The prompt pack includes a thumbnail, alternate view, detail showcase, technical presentation layout, material presentation layout, and video cover.

**Accuracy note:** ChatGPT cannot inspect FBX/OBJ/BLEND files directly through this dashboard. Attach a rendered screenshot of the actual model as the image reference. Prompts instruct the image generator not to invent model geometry or technical features. Technical layouts are placeholders, not proof of topology, UVs, rigging, animation, or PBR maps.

## Run locally
- Node.js 20.9+
- npm

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Current limitations
- Storage is local filesystem + JSON, not production cloud storage.
- No app authentication or user isolation; do not expose publicly until these are implemented.
- ChatGPT image generation is a manual handoff, not a programmatic API call.
- Generated images are not automatically imported back from ChatGPT yet; attach/upload them manually.
- No actual turntable video generation yet. A video cover prompt is included; real video needs Blender/FFmpeg or a separate video workflow.
- No CGTrader/Fab login or upload is automated. Final publishing remains assisted and user-approved.
- Listing generation must not claim unverified rigging, animation, PBR, topology, polygon counts or formats.
