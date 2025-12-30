[Stability Matrix](https://github.com/LykosAI/StabilityMatrix) is an excellent tool for accessing many different Stable Diffusion WebUIs.

(Support them --and get access to early features-- check out their [Patreon](https://www.patreon.com/c/StabilityMatrix/posts) or [GitHub](https://github.com/LykosAI/StabilityMatrix) for additional sponsoring opportunities)

It is also a handy tool for maintaining downloaded Models and LoRAs.

Because it has a [different directory structure](https://github.com/LykosAI/StabilityMatrix/blob/main/StabilityMatrix.Core/Models/Packages/ComfyUI.cs#L49) than ComfyUI, a folder mapping is needed to use its locations with ComfyUI.

To use the models that Stability Matrix downloads, we need an `extra_model_paths.yaml` file. 
Considering we will mount it as `/StabilityMatrix`, here is an example file (noting that here I consider `DiffusionModels` also `checkpoints`):


```yaml
#Rename this to extra_model_paths.yaml and ComfyUI will load it

#config for comfyui
#your base path should be either an existing comfy install or a central folder where you store all of your models, loras, etc.

stability_matrix:
  base_path: /StabilityMatrix
  # You can use is_default to mark that these folders should be listed first, and used as the default dirs for eg downloads
  is_default: true
  checkpoints: |
    StableDiffusion
    DiffusionModels
  diffusers: Diffusers
  clip_vision: ClipVision
#     configs: models/configs/
  controlnet: |
    ControlNet
    T2IAdapter
  diffusion_models: |
    StableDiffusion
    DiffusionModels
#                  models/guidance_models
#                  models/diffusion_models
#                  models/unet
  embeddings: Embeddings
  gligen: GLIGEN
  hypernetworks: Hypernetwork
  ipadapter: |
    IpAdapter
    IpAdapters15
    IpAdaptersXl
  loras: |
    Lora
    LyCORIS
  prompt_expansion: PromptExpansion
  sams: Sams
  text_encoders: TextEncoders
  ultralytics: Ultralytics
  ultralytics_bbox: Ultralytics/bbox
  ultralytics_segm: Ultralytics/segm

  unet:
    DiffusionModels
  upscale_models: |
    ESRGAN
    RealESRGAN
    SwinIR
  vae: VAE
  vae_approx: ApproxVAE
#     audio_encoders: models/audio_encoders/
#     model_patches: models/model_patches/
```
We place this file in the same location as our `compose.yaml` for simple access.

The following are also needed for your `compose.yaml` (you will need to adapt the source paths to match your setup, and match/expand content around the `[...]` entries):

```yaml
[...]
   volumes:
      - /INSTALL_PATH/StabilityMatrix/Data/Models:/StabilityMatrix
      - ./extra_model_paths.yaml:/extra_model_paths.yaml:ro
[...]
    environment:
      - COMFY_CMDLINE_EXTRA=[...] --extra-model-paths-config=/extra_model_paths.yaml
[...]
```