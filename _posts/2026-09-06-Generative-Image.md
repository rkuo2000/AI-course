---
layout: post # 指定文章佈局，通常是 post
title: Generative Image
date: 2026-09-06 08:00:00 +0800 # 發表日期和時間 (請根據您當前的時區調整 +0800 代表 UTC+8)
categories: [Lecture] # 文章分類，您可以自訂
tags: [AIGC] # 文章標籤，您可以自訂
description: Text-to-Image, Text-to-3D, Image-to-3D
mathjax: false # 如果這篇文章不需要顯示數學公式，請設false
comments: false # 如果這篇文章需要啟用評論，請設為 true

---
## Text-to-Image
#### News: [An A.I.-Generated Picture Won an Art Prize. Artists Aren’t Happy.](https://www.nytimes.com/2022/09/02/technology/ai-artificial-intelligence-artists.html)
![](https://static01.nyt.com/images/2022/09/01/business/00roose-1/merlin_212276709_3104aef5-3dc4-4288-bb44-9e5624db0b37-superJumbo.jpg?quality=75&auto=webp)

---
### Diffusion Models
#### Paper: [High-Resolution Image Synthesis with Latent Diffusion Models](https://arxiv.org/abs/2112.10752)
![](https://miro.medium.com/v2/resize:fit:720/format:webp/0*rW_y1kjruoT9BSO0.png)

#### Blog: [Introduction to Diffusion Models for Machine Learning](https://www.assemblyai.com/blog/diffusion-models-for-machine-learning-introduction/)

### [Introduction to Diffusion Models](https://huggingface.co/learn/computer-vision-course/en/unit5/generative-models/diffusion-models/introduction)
Major Variants of Diffusion models: <br>

#### Denoising diffusion probabilistic models (DDPMs):
DDPMs are models that employ latent variables to estimate the probability distribution. From this point of view, DDPMs can be viewed as a special kind of variational auto-encoders (VAEs), where the forward diffusion stage corresponds to the encoding process inside VAE, while the reverse diffusion stage corresponds to the decoding process.

#### Noise conditioned score networks (NCSNs):
It is based on training a shared neural network via score matching to estimate the score function (defined as the gradient of the log density) of the perturbed data distribution at different noise levels.

#### Stochastic differential equations (SDEs):
It represents an alternative way to model diffusion, forming the third subcategory of diffusion models. Modeling diffusion via forward and reverse SDEs leads to efficient generation strategies as well as strong theoretical results. This can be viewed as a generalization over DDPMs and NCSNs.
![](https://huggingface.co/datasets/hwaseem04/Documentation-files/resolve/main/CV-Course/diffusion-sub-categories.png)

---
### [Understanding Diffusion Models: An Essential Guide for AEC Professionals](https://developer.nvidia.com/blog/understanding-diffusion-models-an-essential-guide-for-aec-professionals/)
![](https://developer-blogs.nvidia.com/wp-content/uploads/2024/07/diffusion-model-building.gif)

---
### [Midjourney](https://www.midjourney.com/)
#### [Model Versions](https://docs.midjourney.com/docs/model-versions)
Version 6.1 was released on July 30, 2024 as the new default model. It produces more coherent images with more precise details and textures, and generates images approximately 25% faster than Version 6.<br>
<p>
<img width="50%" height="50%" src="https://cdn.document360.io/3040c2b6-fead-4744-a3a9-d56d621c6c7e/Images/Documentation/poppies-v6-1.png">
<img width="50%" height="50%" src="https://cdn.document360.io/3040c2b6-fead-4744-a3a9-d56d621c6c7e/Images/Documentation/collage-v6-1.png">
</p>

* **Forward Diffusion Process:** The diffusion model starts by taking an input image and gradually adding Gaussian noise.

* **Noise Accumulation:** The model continues to add more noise to the image. After each addition, randomized image sections are covered in noise until the original image is transformed into a noisy or grain-covered version. More noise will result in a more different generation, while less will produce a more similar generation to the original image.

* **Denoising Process:** After adding the desired amount of noise, which Midjourney users can partially control with prompt weighting, the model learns to recover the original image by reversing the noising process.

* **Iterative Refinement:** Denoising is performed iteratively, gradually reducing the noise level in the image. At each step, the diffusion model improves the image’s quality and ability to refine over time.

* **Training and Predictive Learning:** The steps above repeat for as many images in the training dataset as possible. The model eventually learns to predict the original image from the noisy image.

* **Generating New Data:** Once the model is trained, it creates new images by passing random noise samples and generating the colors and shapes from the patterns the model picked up during training. This creates unique images similar to the training data but slightly different, resulting in various possible outputs.

---
### [DALL.E, E2, and storyDALL-E](https://zhangtemplar.github.io/dalle/)

### [DALL.E](https://openai.com/blog/dall-e/)
DALL·E is a 12-billion parameter version of GPT-3 trained to generate images from text descriptions, using a dataset of text–image pairs. <br>
#### Paper: [Zero-Shot Text-to-Image Generation](https://arxiv.org/abs/2102.12092)
#### Code: [openai/DALL-E](https://github.com/openai/DALL-E)
The overview of DALL-E could be illustrated as below. It contains two components: for image, VQGAN (vector quantized GAN) is used to map the 256x256 image to a 32x32 grid of image token and each token has 8192 possible values; then this token is combined with 256 BPE=encoded text token is fed into to train the autoregressive transformer. The text token is set to 256 by maximal.
<p><img width="50%" height="50%" src="https://raw.githubusercontent.com/zhangtemplar/zhangtemplar.github.io/master/uPic/2022_09_30_16_08_31_105325789-46d94700-5bcd-11eb-9c91-818e8b5d6a35.jpeg"></p>

---
### [DALL.E-2](https://openai.com/dall-e-2/)
**Paper:** [Hierarchical Text-Conditional Image Generation with CLIP Latents](https://arxiv.org/abs/2204.06125)<br>
![](https://pic3.zhimg.com/80/v2-e096e3cf8a1e7a9f569b18f658da574e_720w.jpg)

---
### [How Does DALL·E 2 Work?](https://medium.com/augmented-startups/how-does-dall-e-2-work-e6d492a2667f)
Compared to DALL·E’s 12-billion parameters, DALL·E 2 works on a 3.5-billion parameter model and another 1.5-billion parameter model to enhance the resolution of its images.

#### DALL·E 2 image generation process
![](https://miro.medium.com/v2/resize:fit:720/format:webp/1*w2W7tw7LtDOvToKNPE34lw.png)

#### CLIP Training
![](https://miro.medium.com/v2/resize:fit:720/format:webp/1*I0VlIbh5eMXBQ2UysUvmSA.gif)

#### Diffusion Models
![](https://miro.medium.com/v2/resize:fit:720/format:webp/1*bcpdCHJOmQ_05rbq_EIYCg.gif)
Diffusion models are transformer-based generative models. They take a piece of data, for example, a photo, and gradually add noise over timesteps, until it is not recognizable. And from that point, they try to reconstruct the image to its original form. In doing so, they learn how to generate images or any other kind of data.

---
### [LAION-5B Dataset](https://laion.ai/blog/laion-5b/)
5.85 billion CLIP-filtered image-text pairs<br>
#### Paper: [LAION-5B: An open large-scale dataset for training next generation image-text models](https://arxiv.org/abs/2210.08402)
![](https://lh5.googleusercontent.com/u4ax53sZ0oABJ2tCt4FH6fs4V6uUQ_DRirV24fX0EPpGLMZrA8OlknEohbC0L1Nctvo7hLi01R4I0a3HCfyUMnUcCm76u86ML5CyJ-5boVk_8E5BPG5Z2eeJtPDQ00IhVE-camk4)

---
### [DALL.E-3](https://openai.com/dall-e-3)
#### Paper: [Improving Image Generation with Better Captions](https://cdn.openai.com/papers/dall-e-3.pdf)
Dataset Recaptioning<br>
![](https://github.com/rkuo2000/AI-course/raw/main/images/DALL-E3_Descriptive_Synthetic_Captions.png)

---
### [Stability.ai](https://stability.ai/)
#### Code: [Stable Diffusion](https://github.com/CompVis/stable-diffusion)
![](https://github.com/CompVis/stable-diffusion/raw/main/assets/stable-samples/txt2img/merged-0005.png)
![](https://github.com/CompVis/stable-diffusion/raw/main/assets/stable-samples/txt2img/merged-0007.png)

---
### [Imagen](https://imagen.research.google/)
#### Paper: [Photorealistic Text-to-Image Diffusion Models with Deep Language Understanding](https://arxiv.org/abs/2205.11487)
#### Blog: [How Imagen Actually Works](https://www.assemblyai.com/blog/how-imagen-actually-works/)
![](https://www.assemblyai.com/blog/content/images/size/w1000/2022/06/imagen_examples.png)
 
---
### [SDXL](https://github.com/stability-ai/generative-models)
#### Paper: [SDXL: Improving Latent Diffusion Models for High-Resolution Image Synthesis](https://arxiv.org/abs/2307.01952)<br>
![](https://github.com/Stability-AI/generative-models/blob/main/assets/000.jpg?raw=true)

#### Kaggle: [https://www.kaggle.com/code/rkuo2000/sdxl-base-1-0](https://www.kaggle.com/code/rkuo2000/sdxl-base-1-0)

---
### [Transfusion](https://arxiv.org/html/2408.11039v1)
#### Paper: [Transfusion: Predict the Next Token and Diffuse Images with One Multi-Modal Model](https://www.arxiv.org/abs/2408.11039)
#### Code: [https://github.com/lucidrains/transfusion-pytorch](https://github.com/lucidrains/transfusion-pytorch)
![](https://github.com/lucidrains/transfusion-pytorch/raw/main/transfusion.png)

---
### [SD 3.5](https://stability.ai/news/introducing-stable-diffusion-3-5)
SD3.5-Medium Model<br>
![](https://huggingface.co/stabilityai/stable-diffusion-3.5-medium/resolve/main/mmdit-x.png)
SD3.5-Large Model<br>
![](https://huggingface.co/stabilityai/stable-diffusion-3.5-large/media/main/mmdit.png)

---
### [FLUX1.1 pro](https://blackforestlabs.ai/announcing-flux-1-1-pro-and-the-bfl-api/)
#### Code: [https://github.com/black-forest-labs/flux](https://github.com/black-forest-labs/flux)

#### [Flux.1-dev](https://huggingface.co/black-forest-labs/FLUX.1-dev)
#### [Flux.2-dev](https://huggingface.co/black-forest-labs/FLUX.2-dev)
![](https://huggingface.co/black-forest-labs/FLUX.2-dev/media/main/teaser_editing.png)

---
## Deep Generative Models - Survey
#### Paper: [Personalized Image Generation with Deep Generative Models: A Decade Survey](https://arxiv.org/html/2502.13081v1)
![](https://arxiv.org/html/2502.13081v1/x3.png)

---
### [OpenAI 4o Image Generation](https://openai.com/index/introducing-4o-image-generation/)
#### Paper: [An Empirical Study of GPT-4o Image Generation Capabilities](rxiv.org/abs/2504.05979)

---
### [DeepMind Imagen](https://deepmind.google/models/imagen/)

---
### [Gemini NanoBanana](https://gemini.google/overview/image-generation/)

---
### [DiT w/ RAE](https://rae-dit.github.io/)
#### model: [nyu-visionx/RAE-collections](https://huggingface.co/nyu-visionx/RAE-collections)
#### Paper: [Diffusion Transformers with Representation Autoencoders](https://arxiv.org/abs/2510.11690)
![](https://arxiv.org/html/2510.11690v1/x2.png)

---
### Z-Image
#### Paper: [Z-Image: An Efficient Image Generation Foundation Model with Single-Stream Diffusion Transformer](https://arxiv.org/abs/2511.22699)
#### Code: [https://github.com/Tongyi-MAI/Z-Image](https://github.com/Tongyi-MAI/Z-Image)
Scalable Single-Stream DiT (S3-DiT) architecture<br>
![](https://github.com/Tongyi-MAI/Z-Image/raw/main/assets/architecture.webp)

#### Blog: [Z-Image-Turbo 深度實測與技術解說（與 FLUX 系列比較）](https://vocus.cc/article/692fbbb5fd897800016693b3)
* Z-Image 提出的 S3-DiT （Scalable Single-Stream Diffusion Transformer）架構，有效的減少模型所需參數量。
* Z-Image 提出的 D-DMD（Decoupled Distribution Matching Distillation）演算法，實現高品質的少步數生成 。

---
### [MiniMAX H3](https://github.com/MiniMax-AI/MiniMax-H3)
#### Paper: [Minimax H3 Restyle: Taming 33B Video Generation Models for Content-Preserving Style Transfer](https://arxiv.org/html/2612.20806v2)

---
#### Paper: [Can MiniMax-H3 Reason About the Physical World? An Evaluation of Omni-Modal Generative Model](https://arxiv.org/html/2609.18323v1)
![](https://arxiv.org/html/2609.18323v1/fig1.png)

---
## Tools
### [ComfyUI](https://github.com/comfyanonymous/ComfyUI)
[ComfyUI download](https://www.comfy.org/zh-cn/download)<br>

---
### Krita

#### 安裝與 ComfyUI 工作流匯入（建築景觀與室內設計應用)
<iframe width="986" height="530" src="https://www.youtube.com/embed/k8qoo1hFPic" title="Krita-AI-Diffusion 新功能教學：安裝與 ComfyUI 工作流匯入（建築景觀與室內設計應用）" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

#### FLUX.1[dev]模型在Krita完美整合
<iframe width="994" height="528" src="https://www.youtube.com/embed/Y99_C0C28UE" title="FLUX.1[dev]模型在Krita完美整合:安裝和使用教學&quot;FLUX.1[dev] in Krita: Step-by-Step Installation and Usage Tutorial&quot;" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---
### [ChronoEdit](https://github.com/nv-tlabs/ChronoEdit)
#### Paper: [ChronoEdit: Towards Temporal Reasoning for Image Editing and World Simulation](https://arxiv.org/abs/2510.04290)
#### Code: [https://github.com/nv-tlabs/ChronoEdit](https://github.com/nv-tlabs/ChronoEdit)

<iframe width="970" height="546" src="https://www.youtube.com/embed/76XDPC_E4mI" title="AI真的在思考了！NVIDIA Chrono Edit深度教程：从图片编辑到世界模拟" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---
## AIGC Prompts
### [AI-pose Gallery](https://ai-pose-gallery.anhao.app/)

#### 東方水墨藝術旗袍人像
```
9:16直式高級東方水墨藝術旗袍電影人像，主題「潑墨山河・蒼煙遠影」。
26歲成年東方女性，氣質清冷沉靜、空靈高遠。精緻立體鵝蛋臉，清透鳳眼，淡然神情。霧灰暈染眼妝、細緻黑色眼線、低飽和豆沙唇。黑色長髮鬆散側盤，幾縷髮絲自然垂落，銀色水滴髮簪。
身穿月白與深墨拼色水墨藝術旗袍，霧面真絲與半透明紗質，斜襟立領、無袖修身。衣身以濃淡潑墨筆觸繪出遠山與流水，墨色從肩部向裙襬自然暈染，搭配不規則漸層薄紗側片與俐落側開衩。
身體微側，左手輕提紗片，右手自然垂落，目光平視遠方。場景為極簡水墨空間，背景暈染遠山與留白宣紙肌理，地面淺水倒影。柔和側光與薄霧，真實絲綢與肌膚質感，七分身構圖，高級藝術時尚攝影。
負面提示詞：多手指、少手指、手指融合、手部畸形、多手、錯誤解剖、過度水墨遮蓋人物、背景雜亂、動漫、Q版、塑膠皮膚、模糊、低畫質。
```
![](https://github.com/rkuo2000/AI-course/blob/main/assets/images/MetaImage_SplashInk_Portrait.webp?raw=true)

---
## Text-to-3D
### Advances in 3D Generation : A Survey
#### Paper: [Advances in 3D Generation: A Survey](https://arxiv.org/html/2401.17807v1)

---
### Shap-E
#### Paper: [Shap-E: Generating Conditional 3D Implicit Functions](https://arxiv.org/abs/2305.02463)
#### Code: [https://github.com/openai/shap-e](https://github.com/openai/shap-e)
#### Kaggle: [https://www.kaggle.com/rkuo2000/shap-e](https://www.kaggle.com/rkuo2000/shap-e)

---
### [MVdiffusion](https://mvdiffusion.github.io/)
#### Paper: [MVDiffusion: Enabling Holistic Multi-view Image Generation with Correspondence-Aware Diffusion](https://arxiv.org/abs/2307.01097)
#### Code: [https://github.com/Tangshitao/MVDiffusion](https://github.com/Tangshitao/MVDiffusion)
![](https://github.com/Tangshitao/MVDiffusion/raw/main/assets/teaser.gif)

---
### [MVDream](https://mv-dream.github.io/)
#### Paper: [MVDream: Multi-view Diffusion for 3D Generation](https://arxiv.org/abs/2308.16512)
#### Code: [https://github.com/bytedance/MVDream](https://github.com/bytedance/MVDream)
#### Kaggle: [https://www.kaggle.com/rkuo2000/mvdream](https://www.kaggle.com/rkuo2000/mvdream)
![](https://mv-dream.github.io/static/architecture.jpg)

---
### [3D-GPT](https://chuny1.github.io/3DGPT/3dgpt.html)
#### Paper: [3D-GPT: Procedural 3D Modeling with Large Language Models](https://arxiv.org/abs/2310.12945)
![](https://chuny1.github.io/3DGPT/static/images/main.png)

---
### [Edify 3D](https://research.nvidia.com/labs/cosmos-lab/edify-3d/)
#### Paper: [Edify 3D: Scalable High-Quality 3D Asset Generation](https://arxiv.org/html/2411.07135v1)

<iframe width="1289" height="725" src="https://www.youtube.com/embed/AJWTUvXA0Wc" title="Immersive Desert World -- From Idea to 3D Scene in Three Minutes | NVIDIA Research" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---
### [Tripo3D](https://studio.tripo3d.ai/)

---
### GATOR
#### Paper: [GATOR: Generative and Agentic 3D Object Reconstruction From Casual Images](https://arxiv.org/html/2610.11215v1)
![](https://arxiv.org/html/2610.11215v1/model_overview.png)

---
## Image-to-3D

### [Zero123++](https://stability.ai/news-updates/stable-zero123-3d-generation)
#### Paper: [Zero123++: a Single Image to Consistent Multi-view Diffusion Base Model](https://arxiv.org/abs/2310.15110)
#### Code: [https://github.com/SUDO-AI-3D/zero123plus](https://github.com/SUDO-AI-3D/zero123plus)

#### Kaggle: [https://www.kaggle.com/code/rkuo2000/zero123plus](https://www.kaggle.com/code/rkuo2000/zero123plus)
#### Kaggle: [https://www.kaggle.com/code/rkuo2000/zero123-controlnet](https://www.kaggle.com/code/rkuo2000/zero123-controlnet)

---
### TripoSR
#### Paper: [TripoSR: Fast 3D Object Reconstruction from a Single Image](https://arxiv.org/html/2403.02151v1)
#### Code: [https://github.com/VAST-AI-Research/TripoSR](https://github.com/VAST-AI-Research/TripoSR)
![](https://arxiv.org/html/2403.02151v1/teaser-results.png)

---
### Direct3D
#### Paper: [Direct3D: Scalable Image-to-3D Generation via 3D Latent Diffusion Transformer](https://arxiv.org/html/2405.14832v2)
![](https://arxiv.org/html/2405.14832v2/pipeline_final.png)

---
### Hi3D
#### Paper: [Hi3D: Pursuing High-Resolution Image-to-3D Generation with Video Diffusion Models](https://arxiv.org/html/2409.07452v1)
#### Code: [https://github.com/yanghb22-fdu/Hi3D-Official](https://github.com/yanghb22-fdu/Hi3D-Official)
![](https://github.com/yanghb22-fdu/Hi3D-Official/raw/main/asserts/pipeline.png)
![](https://github.com/yanghb22-fdu/Hi3D-Official/raw/main/asserts/demo01.gif)

---
### Depth Pro
#### Paper: [Depth Pro: Sharp Monocular Metric Depth in Less Than a Second](https://arxiv.org/abs/2410.02073)
#### Code: [https://github.com/apple/ml-depth-pro](https://github.com/apple/ml-depth-pro)
![](https://github.com/apple/ml-depth-pro/raw/main/data/depth-pro-teaser.jpg)

---
### TripoSG
### Paper: [TripoSG: High-Fidelity 3D Shape Synthesis using Large-Scale Rectified Flow Models](https://arxiv.org/html/2502.06608v3)
![](https://arxiv.org/html/2502.06608v3/pipeline.png)

---
### Hunyuan3D
#### Paper: [Hunyuan3D 2.5: Towards High-Fidelity 3D Assets Generation with Ultimate Details](https://arxiv.org/abs/2506.16504)
#### Code: [https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1)
![](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1/raw/main/assets/images/pipeline.png)

---
### Depth Anything
#### Paper: [Depth Anything 3: Recovering the Visual Space from Any Views](https://arxiv.org/abs/2511.10647)
#### Github: [https://github.com/ByteDance-Seed/depth-anything-3](https://github.com/ByteDance-Seed/depth-anything-3)
![](https://github.com/ByteDance-Seed/Depth-Anything-3/raw/main/assets/images/demo320-2.gif)
![](https://arxiv.org/html/2511.10647v1/figs/pdfs/pipeline.png)

---
### SAM 3D
#### Paper: [SAM 3D: 3Dfy Anything in Images](https://arxiv.org/html/2511.16624v2)
#### Code: [https://github.com/facebookresearch/sam-3d-objects](https://github.com/facebookresearch/sam-3d-objects)
![](https://github.com/facebookresearch/sam-3d-objects/raw/main/doc/kidsroom_transparent.gif)

---
### TRELLIS.2
#### Paper: [Native and Compact Structured Latents for 3D Generation](https://arxiv.org/html/2512.14692v1)
#### Code: [https://github.com/microsoft/trellis.2](https://github.com/microsoft/trellis.2)
![](https://arxiv.org/html/2512.14692v1/overview_v5.png)
![](https://arxiv.org/html/2512.14692v1/representation.png)
![](https://arxiv.org/html/2512.14692v1/scvae_v3.png)
![](https://arxiv.org/html/2512.14692v1/results_v4.png)

---
### [Pixel3D](https://pixal3d.ai/)
#### Paper: [Pixal3D: Pixel-Aligned 3D Generation from Images](https://arxiv.org/html/2605.10922v1)
![](https://arxiv.org/html/2605.10922v1/pixal3d_pipeline.png)

---
### Flux3D
#### Paper: [FLUX3D: High-Fidelity 3D Gaussian Generation with Diffusion-Aligned Sparse Representation](https://arxiv.org/html/2606.24874v1)
![](https://arxiv.org/html/2606.24874v1/pipeline.png)

<br>
<br>

*This site was last updated {{ site.time | date: "%B %d, %Y" }}.*


