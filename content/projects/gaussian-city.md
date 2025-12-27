---
title: GaussianCity
slug: gaussian-city
author: Haozhe Xie
type: project
date: 2024-05-24T08:00:00+00:00
sidebar: false
featureImg: "/projects/GaussianCity/GaussianCity-Thumbnail.webp"
desc: "Faster 3D city generation using Gaussian Splatting."
readingTime: 30
categories:
- Research
tags:
- 3D Generation
- City Generation
- Gaussian Splatting
- AIGC
---

{{% row %}}
{{% column class="col-lg-10 col-md-9 col-8" %}}
#### Generative Gaussian Splatting for Unbounded 3D City Generation

[Haozhe Xie](https://infinitescript.com), [Zhaoxi Chen](https://frozenburning.github.io/), [Fangzhou Hong](https://hongfz16.github.io/), [Ziwei Liu](https://liuziwei7.github.io/)

S-Lab, Nanyang Technological University

![Counter nofancybox](https://api.infinitescript.com/badgen/count?name=hzxie/GaussianCity)
[![arXiv nofancybox](https://img.shields.io/badge/arXiv-2406.06526-b31b1b.svg)](https://arxiv.org/abs/2406.06526)
[![HuggingFace nofancybox](https://img.shields.io/badge/%F0%9F%A4%97-Hugging%20Face-orange)](https://huggingface.co/spaces/hzxie/gaussian-city)
[![GitHub nofancybox](https://img.shields.io/github/stars/hzxie/GaussianCity?style=social)](https://github.com/hzxie/GaussianCity)
{{% /column %}}
{{% column class="col-lg-2 col-md-3 col-4" %}}
![Logo nofancybox](/projects/GaussianCity/GaussianCity-Logo.webp)
{{% /column %}}
{{% /row %}}

<br>

**TL;DR:** GaussianCity is a framework for efficient unbounded 3D city generation using 3D Gaussian Splatting.
<br>

![Teaser](/projects/GaussianCity/GaussianCity-Teaser.webp)

##### Abstract

3D city generation with NeRF-based methods shows promising generation results but is computationally inefficient. Recently 3D Gaussian Splatting (3D-GS) has emerged as a highly efficient alternative for object-level 3D generation. However, adapting 3D-GS from finite-scale 3D objects and humans to infinite-scale 3D cities is non-trivial. Unbounded 3D city generation entails significant storage overhead (out-of-memory issues), arising from the need to expand points to billions, often demanding hundreds of Gigabytes of VRAM for a city scene spanning 10km<sup>2</sup>. In this paper, we propose **GaussianCity**, a generative Gaussian Splatting framework dedicated to efficiently synthesize unbounded 3D cities with a single feed-forward pass. Our key insights are two-fold: **1)** Compact 3D Scene Representation: We introduce BEV-Point as a highly compact intermediate representation, ensuring that the growth in VRAM usage for unbounded scenes remains constant, thus enabling unbounded city generation. **2)** Spatial-aware Gaussian Attribute Decoder: We present spatial-aware BEV-Point decoder to produce 3D Gaussian attributes, which leverages Point Serializer to integrate the structural and contextual characteristics of BEV points. Extensive experiments demonstrate that GaussianCity achieves state-of-the-art results in both drone-view and street-view 3D city generation. Notably, compared to CityDreamer, GaussianCity exhibits superior performance with a speedup of 60 times (10.72 FPS v.s. 0.18 FPS).

---

{{% row %}}
{{% column class="col-xl-3 col-lg-4 col-md-5" %}}
![Manuscript](/projects/GaussianCity/GaussianCity-Manuscript.webp)
{{% /column %}}
{{% column class="col-xl-9 col-lg-8 col-md-7" %}}
- [Paper](https://arxiv.org/pdf/2406.06526)
- [Poster](https://cvpr.thecvf.com/media/PosterPDFs/CVPR%202025/33407.png)
- [Source Code](https://github.com/hzxie/GaussianCity)
- [Hugging Face](https://huggingface.co/spaces/hzxie/gaussian-city/)

**Citation**

```
@inproceedings{xie2025gaussiancity,
  author       = {Haozhe Xie and
                  Zhaoxi Chen and
                  Fangzhou Hong and
                  Ziwei Liu},
  title        = {Generative Gaussian Splatting for Unbounded 3{D} City Generation},
  booktitle    = {CVPR},
  year         = {2025}
}
```

{{% /column %}}
{{% /row %}}

##### Gallery

{{< gallery width="col-md-6 col-lg-4" urls="/projects/GaussianCity/GC-Example-0.webp,/projects/GaussianCity/GC-Example-1.webp,/projects/GaussianCity/GC-Example-2.webp,/projects/GaussianCity/GC-Example-3.webp,/projects/GaussianCity/GC-Example-4.webp,/projects/GaussianCity/GC-Example-5.webp" >}}

##### Spotlight Video

{{< youtube anDwIXlfjUA >}}

<script>
    let iframe = $('iframe', $('#spotlight-video').next('div')),
        fallback = setTimeout(function() {
            $(iframe).attr(
                'src',
                'https://player.bilibili.com/player.html?isOutside=true&aid=1455572198&bvid=BV1oi421v7JJ&cid=1577702003&page=1&as_wide=1&high_quality=1&danmaku=0'
            )
        }, 3000)

    $(iframe).on('load', function() {
        clearTimeout(fallback)
    })
</script>

##### Related Works

- [CityDreamer: Compositional Generative Model of Unbounded 3D Cities]({{<ref city-dreamer.md>}})
- [CityDreamer4D: Compositional Generative Model of Unbounded 4D Cities]({{<ref city-dreamer-4d.md>}})

##### Acknowledgments

This study is supported by the Ministry of Education, Singapore, under its MOE AcRF Tier 2 (MOET2EP20221- 0012, MOE-T2EP20223-0002), NTU NAP, and under the RIE2020 Industry Alignment Fund – Industry Collaboration Projects (IAF-ICP) Funding Initiative, as well as cash and in-kind contribution from the industry partner(s).

{{< clustrmaps hide="true" >}}
