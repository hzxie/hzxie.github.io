---
title: GRNet
author: Haozhe Xie
type: project
date: 2020-07-03T06:42:00+00:00
featureImg: "/projects/GRNet/GRNet-Thumbnail.jpg"
desc: "Complete the 3D point clouds from partial observations."
readingTime: 30
sidebar: true
categories:
- Research
tags:
- 3D Reconstruction
- Point Cloud Completion
---

#### GRNet: Gridding Residual Network for Dense Point Cloud Completion

Haozhe Xie, Hongxun Yao, Shangchen Zhou, Jiageng Mao, Shengping Zhang, Wenxiu Sun

[![arXiv nofancybox](https://img.shields.io/badge/arXiv-2006.03761-b31b1b.svg)](https://arxiv.org/abs/2006.03761)
[![GitHub nofancybox](https://img.shields.io/github/stars/hzxie/GRNet?style=social)](https://github.com/hzxie/GRNet)

![Teaser](/projects/GRNet/GRNet-Overview.png)

##### Abstract

Estimating the complete 3D point cloud from an incomplete one is a key problem in many vision and robotics applications. Mainstream methods (e.g., PCN and TopNet) use Multi-layer Perceptrons (MLPs) to directly process point clouds, which may cause the loss of details because the structural and context of point clouds are not fully considered. To solve this problem, we introduce 3D grids as intermediate representations to regularize unordered point clouds. We therefore propose a novel Gridding Residual Network (GRNet) for point cloud completion. In particular, we devise two novel differentiable layers, named Gridding and Gridding Reverse, to convert between point clouds and 3D grids without losing structural information. We also present the differentiable Cubic Feature Sampling layer to extract features of neighboring points, which preserves context information. In addition, we design a new loss function, namely Gridding Loss, to calculate the L1 distance between the 3D grids of the predicted and ground truth point clouds, which is helpful to recover details. Experimental results indicate that the proposed GRNet performs favorably against state-of-the-art methods on the ShapeNet, Completion3D, and KITTI benchmarks.

---

{{% row %}}
{{% column class="col-xl-3 col-lg-4 col-md-5" %}}
![Manuscript](/projects/GRNet/GRNet-Manuscript.jpg)
{{% /column %}}
{{% column class="col-xl-9 col-lg-8 col-md-7" %}}
- [Paper](https://arxiv.org/pdf/2006.03761.pdf)
- [Slides](//cdn.infinitescript.com/haozhexie/GRNet-Slides.pdf)
- [Source Code](https://github.com/hzxie/GRNet)

**Citation**

```
@inproceedings{xie2021efficient,
  title={Efficient Regional Memory Network for Video Object Segmentation},
  author={Xie, Haozhe and Yao, Hongxun and Zhou, Shangchen and Zhang, Shengping and Sun, Wenxiu},
  booktitle={CVPR},
  year={2021}
}
```
{{% /column %}}
{{% /row %}}

##### Spotlight Video

{{< youtube doalYIq5jNc >}}

<script>
    let iframe = $('iframe', $('#spotlight-video').next('div')),
        fallback = setTimeout(function() {
            $(iframe).attr(
                'src',
                'https://player.bilibili.com/player.html?cid=209058539&aid=711158940&page=1&as_wide=1&high_quality=1&danmaku=0'
            )
        }, 3000)

    $(iframe).on('load', function() {
        clearTimeout(fallback)
    })
</script>

##### License

This project is open sourced under MIT license.
