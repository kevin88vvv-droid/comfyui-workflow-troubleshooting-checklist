# ComfyUI Workflow Troubleshooting Checklist

A practical checklist for ComfyUI workflows that fail after import, show missing nodes or models, break after an update, or work locally but fail on RunPod/Vast.ai.

## Free browser scanner

**[Scan a workflow JSON privately in your browser](https://kevin88vvv-droid.github.io/comfyui-workflow-troubleshooting-checklist/)**

The scanner inventories node types and model filenames, flags common absolute paths and likely credential patterns, and does not upload the workflow. It is a heuristic preflight rather than a runtime test.

## Start with the first failure

Do not debug the final blank image first. Queue the workflow once with batch size `1`, then record:

- The first failing node ID and node type.
- The complete first error block from the ComfyUI terminal or worker log.
- Your ComfyUI version, frontend version, Python version, GPU, and VRAM.
- Whether the same workflow fails in a clean installation.

The first failing node usually separates the problem into one of five groups.

## 1. Red or missing custom nodes

1. Open ComfyUI Manager and run **Install Missing Custom Nodes**.
2. Restart ComfyUI completely, not only the browser tab.
3. Check the startup log for `IMPORT FAILED`.
4. Search the exact missing node type in the ComfyUI Registry and GitHub.
5. Read that node repository's installation instructions and `requirements.txt`.
6. Install only the packages required by the workflow. Large node packs can create dependency conflicts.

If a node was renamed or deleted, replace it with a maintained equivalent that has compatible input and output types.

## 2. Model not found

Match the filename in the workflow exactly. Common locations are:

| Model | Typical folder |
|---|---|
| Checkpoint | `ComfyUI/models/checkpoints/` |
| LoRA | `ComfyUI/models/loras/` |
| VAE | `ComfyUI/models/vae/` |
| ControlNet | `ComfyUI/models/controlnet/` |
| Text encoder | `ComfyUI/models/text_encoders/` or `models/clip/` |
| Diffusion model | `ComfyUI/models/diffusion_models/` |
| Upscaler | `ComfyUI/models/upscale_models/` |

Check file size before downloading again. A tiny `.safetensors` file may be an incomplete download or a Git LFS pointer rather than model weights.

## 3. Workflow broke after an update

1. Save a copy before changing anything.
2. Record the last known-good ComfyUI, frontend, and custom-node versions.
3. Inspect the startup log for failed imports.
4. Disable recently updated custom-node packs in small batches.
5. Test the graph without subgraphs or group nodes if the error references inner node IDs.
6. Restore the last known-good version in a separate environment instead of repeatedly changing the only working installation.

Do not run an unrestricted "update everything" operation on a production workflow without a recoverable snapshot.

## 4. Works locally, fails on RunPod or Vast.ai

Check all of the following:

- The workflow is exported in the correct UI or API format for the target.
- Custom nodes and their Python dependencies are installed in the image or environment.
- Models live on persistent storage and use the paths expected by the worker.
- ComfyUI, frontend, node-pack, CUDA, Torch, and Python versions are compatible.
- Input images, videos, and masks are uploaded or mapped for API execution.
- The service exposes the actual ComfyUI port and the proxy is configured for it.
- The GPU has enough VRAM for the selected model, resolution, frame count, and batch size.

For repeatable deployment, pin versions and build custom nodes into the container image. A network volume is best used for models and outputs, not for Python code that must install dependencies at startup.

## 5. Privacy check before sharing or selling

Search the workflow JSON for:

- Absolute paths such as `/Users/name/`, `/home/name/`, or `C:\\Users\\name\\`.
- API keys, bearer tokens, webhook secrets, and private URLs.
- Client names, private prompts, filenames, and metadata.
- Models, LoRAs, fonts, or assets that buyers are not licensed to receive.

Send a cleaned copy. Never post credentials or private client files in a public GitHub issue, Discord message, or Reddit thread.

## Portable handoff package

A workflow intended for another person should include:

- The cleaned workflow JSON.
- A custom-node manifest with repository URLs and pinned versions.
- A model manifest with exact filenames, folders, and source links.
- Minimum GPU/VRAM and tested environment details.
- Installation and first-run instructions.
- One known-good example input and expected output when licensing permits.

## Need hands-on repair?

If the checklist does not resolve the first failure, the **ComfyUI Workflow Rescue Clinic** covers one workflow and one target environment. It includes diagnosis, a repaired workflow when technically possible, a dependency manifest, handoff instructions, and one follow-up repair round.

Founding-customer price: **US$49 for the first five orders**.

**[Submit a workflow for repair](https://kevinspark7706.gumroad.com/l/comfyui-workflow-rescue-clinic)**

Before submitting, use the [case intake template](INTAKE.md) and remove all credentials and private client data.

## Related self-service tool

For creators who share or sell workflows, [ComfyUI Workflow Rescue](https://kevinspark7706.gumroad.com/l/comfyui-workflow-rescue) is an offline preflight and privacy-cleanup tool.

## Disclaimer

This checklist does not guarantee repair. Deleted/private nodes, unavailable models, third-party licensing restrictions, and incompatible hardware may prevent a workflow from being reproduced.
