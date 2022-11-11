How you use the various types of assets available on the site depends on the tool that you're using to generate your images using Stable Diffusion. We've included instructions for a few of them here, but if your tool isn't here, we invite you to open a [Q&A Discussion Post](https://github.com/civitai/civitai/discussions/categories/q-a) providing directions so we can include it here.

## [AUTOMATIC1111](https://github.com/AUTOMATIC1111/stable-diffusion-webui)

### Fine-tuned Model Checkpoints (Dreambooth Models)
1. Download the custom model
1. Place the model inside the `models/Stable-diffusion` directory of your AUTOMATIC1111 Web UI instance
1. Refresh your model list or restart the Stable Diffusion Web UI
1. Select the custom model from the `Stable Diffusion checkpoint` input field
1. Use the trained keyword in a prompt (listed on the custom model's page)
1. Make awesome images!

### Textual Inversions
1. Download the textual inversion
1. Place the textual inversion inside the `embeddings` directory of your AUTOMATIC1111 Web UI instance
1. Use the trained keyword in a prompt (listed on the textual inversion's page)
1. Make awesome images!

### Aesthetic Gradients
0. Install the [Aesthetic Gradients extension](https://github.com/AUTOMATIC1111/stable-diffusion-webui-aesthetic-gradients)
1. Download the aesthetic gradient
1. Place the aesthetic graident inside the `aesthetic_embeddings` directory of your AUTOMATIC1111 Web UI instance
1. Restart the Stable Diffusion Web UI
1. Adjust the aesthetic gradient setting
1. Make awesome images!

### Hypernetwork
1. Download the hypernetwork
1. Place the hypernetwork inside the `models/hypernetworks` directory of your AUTOMATIC1111 Web UI instance
1. Restart the Stable Diffusion Web UI
1. Select the hypernetwork from the `Hypernetwork` input field in settings
1. Adjust the hypernetwork strength using the `Hypernetwork strength` range slider in settings
1. Make awesome images!

## [Cmdr2's Stable Diffusion UI v2](https://stable-diffusion-ui.github.io/)
> 🙏 *Thanks [JeLuF](https://github.com/JeLuF) for providing these directions*

### Fine-tuned Model Checkpoints (Dreambooth Models)
1. Download the custom model in Checkpoint format (.ckpt)
1. Place the model file inside the models\stable-diffusion directory of your installation directory (e.g. C:\stable-diffusion-ui\models\stable-diffusion)
1. Reload the web page to update the model list
1. Select the custom model from the Model list in the Image Settings section
1. Use the trained keyword in a prompt (listed on the custom model's page)

