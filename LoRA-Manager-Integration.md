[LoRA Manager for ComfyUI](https://github.com/willmiao/ComfyUI-Lora-Manager) is a powerful tool (especially when combined with its Chrome/Firefox extension) for downloading Checkpoints, LoRAs, and "recipes" (example images with models, prompts, ...).

(Support the creator --and get access to the browser extension-- on their [Patreon](https://www.patreon.com/PixelPawsAI) or see their [Github](https://github.com/willmiao/ComfyUI-Lora-Manager) for additional sponsoring opportunities)

The following are recommendations for using the tool (and saving its `settings.json` between container restarts or updates).

Extend the `compose.yaml` file to include the following (folders will be placed in the same folder where the `compose.yaml` is located). Make sure to create both `LoraManager` and `LoraManager_Config` folders before restarting the stack so they are owned by the expected UID:GID) 

```yaml
[...]
    volumes:
      - ./LoraManager:/LoraManager
      - ./LoraManager_Config:/home/comfy/.config/ComfyUI-LoRA-Manager
[...]
```