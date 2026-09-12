---
title: GaussianCity
subtitle: 'Generative Gaussian Splatting for Unbounded 3D City Generation'
slug: gaussian-city
author: Haozhe Xie
type: project
date: 2024-05-24T08:00:00+00:00
featureImg: "/projects/GaussianCity/GaussianCity-Thumbnail.webp"
desc: "Faster 3D city generation using Gaussian Splatting."
categories:
- Research
tags:
- 3D Generation
- City Generation
- Gaussian Splatting
- AIGC
paper:
  authors:
    - {name: "Haozhe Xie", url: "https://haozhexie.com/about/"}
    - {name: "Zhaoxi Chen", url: "https://frozenburning.github.io/"}
    - {name: "Fangzhou Hong", url: "https://hongfz16.github.io/"}
    - {name: "Ziwei Liu", url: "https://liuziwei7.github.io/"}
  affiliation: "S-Lab, Nanyang Technological University"
  venue: "IEEE/CVF Conference on Computer Vision and Pattern Recognition"
  venueShort: "CVPR 2025"
  doi: "10.1109/CVPR52734.2025.00573"
  arxiv: "2406.06526"
  ghRepo: "hzxie/GaussianCity"
  counter: "hzxie/GaussianCity"
  logo: "/projects/GaussianCity/GaussianCity-Logo.webp"
  manuscript: "/projects/GaussianCity/GaussianCity-Manuscript.webp"
  award: {label: "Top 1 Hugging Face Space", href: "https://huggingface.co/spaces?date=2025-W11"}
  bibtex: |
    @inproceedings{xie2025gaussiancity,
      author       = {Haozhe Xie and
                      Zhaoxi Chen and
                      Fangzhou Hong and
                      Ziwei Liu},
      title        = {Generative Gaussian Splatting for Unbounded 3{D} City Generation},
      booktitle    = {CVPR},
      year         = {2025}
    }
links:
  - {label: "Paper", href: "https://arxiv.org/pdf/2406.06526", icon: "far fa-file-pdf"}
  - {label: "Poster", href: "https://cvpr.thecvf.com/media/PosterPDFs/CVPR%202025/33407.png", icon: "far fa-image"}
  - {label: "Code", href: "https://github.com/hzxie/GaussianCity", icon: "fab fa-github"}
  - {label: "Live Demo", href: "https://huggingface.co/spaces/hzxie/gaussian-city/", icon: "fas fa-rocket"}
related:
  - "city-dreamer.md"
  - "city-dreamer-4d.md"
---

**TL;DR:** GaussianCity is a framework for efficient unbounded 3D city generation using 3D Gaussian Splatting.
<br>

![Teaser](/projects/GaussianCity/GaussianCity-Teaser.webp)

## Abstract

3D city generation with NeRF-based methods shows promising generation results but is computationally inefficient. Recently 3D Gaussian Splatting (3D-GS) has emerged as a highly efficient alternative for object-level 3D generation. However, adapting 3D-GS from finite-scale 3D objects and humans to infinite-scale 3D cities is non-trivial. Unbounded 3D city generation entails significant storage overhead (out-of-memory issues), arising from the need to expand points to billions, often demanding hundreds of Gigabytes of VRAM for a city scene spanning 10km<sup>2</sup>. In this paper, we propose **GaussianCity**, a generative Gaussian Splatting framework dedicated to efficiently synthesize unbounded 3D cities with a single feed-forward pass. Our key insights are two-fold: **1)** Compact 3D Scene Representation: We introduce BEV-Point as a highly compact intermediate representation, ensuring that the growth in VRAM usage for unbounded scenes remains constant, thus enabling unbounded city generation. **2)** Spatial-aware Gaussian Attribute Decoder: We present spatial-aware BEV-Point decoder to produce 3D Gaussian attributes, which leverages Point Serializer to integrate the structural and contextual characteristics of BEV points. Extensive experiments demonstrate that GaussianCity achieves state-of-the-art results in both drone-view and street-view 3D city generation. Notably, compared to CityDreamer, GaussianCity exhibits superior performance with a speedup of 60 times (10.72 FPS v.s. 0.18 FPS).

## Spotlight Video

{{< spotlight-video youtube="anDwIXlfjUA"
                    bilibili="isOutside=true&aid=1455572198&bvid=BV1oi421v7JJ&cid=1577702003" >}}

{{< clustrmaps hide="true" >}}
