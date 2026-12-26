# Göktürk AI Cinematic Prompt Builder

Turn a scene outline into a timed video prompt, directly in your browser. English is the default language. Select **TR** for Turkish.

## Try it

Open **index.html** in a browser. No installation, account, network connection or API key is required.

The Ergenekon example opens with a blacksmith striking hot iron. Switch models to see how the same scene reads in each format. Choose **Clear** to start your own scene.

1. Select the model used by your platform, then set the aspect ratio and duration. Choose Generic for other models.
2. Write one shot per line. The builder divides the action time evenly. A 9-second scene with two shots and a 1-second hold gives each shot 4 seconds.
3. Describe the cast, wardrobe, setting, light, props and first frame. Attach reference files in your video platform and match their labels to the prompt.
4. Override individual shots using Action :: Camera :: Sound :: End state. Leave a column empty to skip it. Example — The hawk takes flight :: Tilt up :: Wings beating :: Empty branch. Set framing and movement. Add speaker names, exact dialogue and environmental sounds. Music is off by default.
5. Copy the prompt or download TXT or JSON before closing the page. If clipboard access is blocked, copy the selected text manually. Move exclusions to a separate negative prompt field if your platform provides one.

Language switching changes controls and generated instructions while preserving your text. To replace the example with the current language version, choose **Load sample**. Scene data stays in the browser. JSON contains the fields and prompt for your records. The app does not generate video or call model APIs.

## Compare eight profiles

Compare 8 models downloads eight versions of your current scene in one TXT file. Only the two Higgsfield writing guides below are provider guidance for the requested eight profiles. Other linked writing guides come from the developers or their cloud documentation. The templates are our interpretation. For Kling 4.5 Preview use the reference field for the opening frame and the last shot’s end state for the closing frame.

For an A/B comparison, render Generic and the matching profile on the same model. Keep source frames, duration, resolution, audio settings and seed fixed where possible. Repeat three times. Score action order, continuity, camera accuracy, speech and sound, and the end hold from 0 to 2 each. Track usable takes and cost per usable take. No generation benchmark has been run.

## Templates and sources

| Template | Timing guidance | Structure |
| --- | --- | --- |
| [Seedance 2.0](https://docs.byteplus.com/en/docs/modelark/seedance-2-0-prompt-guide) | 4–15s | Camera-led timeline |
| [Seedance 2.5](https://docs.byteplus.com/fr/docs/modelark/seedance-2-5-prompt-guide) | 4–30s | Subject, action and explicit end states |
| [Seedance 2.6](https://higgsfield.ai/blog/how-to-make-videos-with-seedance-2-6) | 4–30s | Tagged subjects and state carryover |
| [Kling 4.0](https://kling.ai/quickstart/kling-4-model-user-guide) | 3–30s | Asset roles, settings, events and audio |
| [Kling 4.5 Preview](https://kling.ai/feature/kling-4-5-preview) | 3–45s | Physical transitions between keyframes |
| [Muse Video 2](https://higgsfield.ai/blog/muse-2-0-on-higgsfield) | 4–30s | Compact time cues, concrete light and quoted speech |
| [Magi 2](https://sand.ai/resource/magi-2-prompt-guide/) | 4–30s | Explicit cuts, camera style and synchronous sound |
| [HappyWan](https://docs.modelstudio.console.alibabacloud.com/en/model-studio/happywan-video-generation-prompt-guide) | Up to 45 seconds | Global continuity and sound followed by individual shots |
| [Seedance 2.0 Fast](https://fal.ai/models/bytedance/seedance-2.0/fast/text-to-video/api) | 4–15 seconds on fal | Reference roles and a [timed storyboard](https://docs.byteplus.com/en/docs/modelark/seedance-2-0-prompt-guide) |
| [Kling 3.0](https://blog.fal.ai/kling-3-0-prompting-guide/) | 3–15 seconds on fal, up to six shots | Numbered actions with camera directions |
| Generic | Check your provider | Shared framing and free-form action |

For Kling's [fal multi_prompt field](https://fal.ai/models/fal-ai/kling-video/v3/standard/text-to-video/api), keep each shot within 512 characters. Check the active model and duration on platforms such as [Manto](https://manto.ai/en/learn/how-to-make-ai-videos). Provider limits may vary. Templates are writing aids. Output quality and generation costs have not been benchmarked.

## Publish on GitHub

Extract the archive. Upload index.html, README.md and LICENSE to the repository root. To host the app with GitHub Pages, select the root of your main branch as the publishing source.

## License

MIT · Copyright 2026 Göktürk AI contributors
