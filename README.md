# Yezhou Yang's personal website

Open [index.html](index.html) in a browser to preview the site locally. It uses plain HTML and CSS with system fonts.

## Publish on GitHub Pages

For a new or empty [imyzyang/imyzyang.github.io repository](https://github.com/imyzyang/imyzyang.github.io), run these commands from this folder.

```sh
git add index.html styles.css figures/ README.md
git commit -m "Build personal website"
git remote add origin https://github.com/imyzyang/imyzyang.github.io.git
git push -u origin main
```

If `origin` already points to the correct repository, skip the `git remote add` command. If the GitHub repository already has commits, clone it, copy `index.html`, `styles.css`, and the `figures/` directory into its root, then commit and push from that checkout to preserve its history.

In the repository, go to **Settings → Pages**. Select **Deploy from a branch**, choose **main** and **/(root)**, and click **Save**. GitHub will publish the site at [imyzyang.github.io](https://imyzyang.github.io/). See [GitHub's Pages setup guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) for details.

## Figure credits

The publication thumbnails are crops from the papers below. Each paper lists its authors and publication details.

| Image | Source |
| --- | --- |
| [vibetoken.webp](figures/vibetoken.webp) | [VibeToken: Scaling 1D Image Tokenizers and Autoregressive Models for Dynamic Resolution Generations](https://openaccess.thecvf.com/content/CVPR2026/papers/Patel_VibeToken_Scaling_1D_Image_Tokenizers_and_Autoregressive_Models_for_Dynamic_CVPR_2026_paper.pdf#page=1), Patel et al., CVPR 2026, Figure 1. |
| [eraseflow.webp](figures/eraseflow.webp) | [EraseFlow: Learning Concept Erasure Policies via GFlowNet-Driven Alignment](https://papers.neurips.cc/paper_files/paper/2025/file/66c9de41210338c9581d5313125b7486-Paper-Conference.pdf#page=6), Kusumba et al., NeurIPS 2025 (Spotlight), Figure 4. |
| [flowchef.webp](figures/flowchef.webp) | [FlowChef: Steering of Rectified Flow Models for Controlled Generations](https://openaccess.thecvf.com/content/ICCV2025/papers/Patel_FlowChef_Steering_of_Rectified_Flow_Models_for_Controlled_Generations_ICCV_2025_paper.pdf#page=1), Patel et al., ICCV 2025, Figure 1. |
| [voila.webp](figures/voila.webp) | [VOILA: Evaluation of MLLMs for Perceptual Understanding and Analogical Reasoning](https://proceedings.iclr.cc/paper_files/paper/2025/hash/adf17e7346b6be4c2f2bb40de572e5bc-Abstract-Conference.html), Yilmaz et al., ICLR 2025, Figure 1. |
| [neural-odes.webp](figures/neural-odes.webp) | [Latent Space Energy-based Neural ODEs](https://arxiv.org/abs/2409.03845), Cheng et al., TMLR 2025, Figure 1. |
| [spright.webp](figures/spright.webp) | [Getting it Right: Improving Spatial Consistency in Text-to-Image Models](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/3260_ECCV_2024_paper.php), Chatterjee et al., ECCV 2024, Figure 3. © The Author(s), under exclusive license to Springer Nature Switzerland AG 2025. |
| [etram.webp](figures/etram.webp) | [eTraM: Event-based Traffic Monitoring Dataset](https://openaccess.thecvf.com/content/CVPR2024/papers/Verma_eTraM_Event-based_Traffic_Monitoring_Dataset_CVPR_2024_paper.pdf#page=1), Verma et al., CVPR 2024 (Highlight), Figure 1. |
| [wouaf.webp](figures/wouaf.webp) | [WOUAF: Weight Modulation for User Attribution and Fingerprinting in Text-to-Image Diffusion Models](https://arxiv.org/abs/2306.04744), Kim et al., CVPR 2024, Figure 2. |
| [carom.webp](figures/carom.webp) | [CAROM: Vehicle Localization and Traffic Scene Reconstruction from Monocular Cameras on Road Infrastructures](https://arxiv.org/abs/2104.00893), Lu et al., ICRA 2021, Figure 1. |
| [robot-learning.webp](figures/robot-learning.webp) | [Robot Learning Manipulation Action Plans by “Watching” Unconstrained Videos from the World Wide Web](https://cdn.aaai.org/ojs/9671/9671-13-13199-1-2-20201228.pdf#page=1), Yang et al., AAAI 2015, Figure 1. © 2015 Association for the Advancement of Artificial Intelligence. |
