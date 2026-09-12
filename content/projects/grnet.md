---
title: GRNet
subtitle: 'Gridding Residual Network for Dense Point Cloud Completion'
author: Haozhe Xie
type: project
date: 2020-07-03T06:42:00+00:00
featureImg: "/projects/GRNet/GRNet-Thumbnail.webp"
desc: "Complete the 3D point clouds from partial observations."
categories:
- Research
tags:
- 3D Reconstruction
- Point Cloud Completion
paper:
  authors:
    - {name: "Haozhe Xie", url: "https://haozhexie.com/about/"}
    - {name: "Hongxun Yao", url: "https://vilab.hit.edu.cn/"}
    - {name: "Shangchen Zhou", url: "https://shangchenzhou.com/"}
    - {name: "Jiageng Mao", url: "https://jiageng.me/"}
    - {name: "Shengping Zhang", url: "https://spzhang.wordpress.com/"}
    - {name: "Wenxiu Sun", url: "http://wenxiusun.com"}
  venue: "European Conference on Computer Vision"
  venueShort: "ECCV 2020"
  doi: "10.1007/978-3-030-58545-7_21"
  arxiv: "2006.03761"
  ghRepo: "hzxie/GRNet"
  manuscript: "/projects/GRNet/GRNet-Manuscript.webp"
  bibtex: |
    @inproceedings{xie2020grnet,
      title={GRNet: Gridding Residual Network for Dense Point Cloud Completion},
      author={Xie, Haozhe and
              Yao, Hongxun and
              Zhou, Shangchen and
              Mao, Jiageng and
              Zhang, Shengping and
              Sun, Wenxiu},
      booktitle={ECCV},
      year={2020}
    }
links:
  - {label: "Paper", href: "https://arxiv.org/pdf/2006.03761.pdf", icon: "far fa-file-pdf"}
  - {label: "Slides", href: "//gateway.infinitescript.com?f=GRNet-Slides.pdf", icon: "far fa-file-powerpoint"}
  - {label: "Code", href: "https://github.com/hzxie/GRNet", icon: "fab fa-github"}
---

**TL;DR:** GRNet completes dense 3D point clouds by regularizing them into 3D grids, with differentiable Gridding, Gridding Reverse, and Cubic Feature Sampling layers and a Gridding Loss that recovers fine details on ShapeNet, Completion3D, and KITTI.

![Teaser](/projects/GRNet/GRNet-Overview.webp)

## Abstract

Estimating the complete 3D point cloud from an incomplete one is a key problem in many vision and robotics applications. Mainstream methods (e.g., PCN and TopNet) use Multi-layer Perceptrons (MLPs) to directly process point clouds, which may cause the loss of details because the structural and context of point clouds are not fully considered. To solve this problem, we introduce 3D grids as intermediate representations to regularize unordered point clouds. We therefore propose a novel Gridding Residual Network (GRNet) for point cloud completion. In particular, we devise two novel differentiable layers, named Gridding and Gridding Reverse, to convert between point clouds and 3D grids without losing structural information. We also present the differentiable Cubic Feature Sampling layer to extract features of neighboring points, which preserves context information. In addition, we design a new loss function, namely Gridding Loss, to calculate the L1 distance between the 3D grids of the predicted and ground truth point clouds, which is helpful to recover details. Experimental results indicate that the proposed GRNet performs favorably against state-of-the-art methods on the ShapeNet, Completion3D, and KITTI benchmarks.

## Spotlight Video

{{< spotlight-video youtube="doalYIq5jNc"
                    bilibili="cid=209058539&aid=711158940" >}}
