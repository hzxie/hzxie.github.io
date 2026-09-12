---
title: Stereo 3D Reconstruction
subtitle: 'Toward 3D Object Reconstruction from Stereo Images'
slug: stereo-3d-reconstruction
author: Haozhe Xie
type: project
date: 2019-10-27T06:42:00+00:00
featureImg: "/projects/Stereo-3D-Reconstruction/Stereo-3D-Reconstruction-Thumbnail.webp"
desc: "Reconstruction the 3D shape of an object from stereo cameras."
categories:
- Research
tags:
- 3D Reconstruction
- Stereo
- Voxel
- Point Cloud
paper:
  authors:
    - {name: "Haozhe Xie", url: "https://haozhexie.com/about/"}
    - {name: "Hongxun Yao", url: "https://vilab.hit.edu.cn/"}
    - {name: "Shangchen Zhou", url: "https://shangchenzhou.com/"}
    - {name: "Shengping Zhang", url: "https://spzhang.wordpress.com/"}
    - {name: "Xiaojun Tong", url: "https://homepage.hit.edu.cn/tongxiaojun"}
    - {name: "Wenxiu Sun", url: "http://wenxiusun.com"}
  venue: "Neurocomputing 463: 444-453"
  venueShort: "Neurocomputing 2021"
  doi: "10.1016/j.neucom.2021.07.089"
  arxiv: "1910.08223"
  ghRepo: "hzxie/Stereo-3D-Reconstruction"
  manuscript: "/projects/Stereo-3D-Reconstruction/Stereo-3D-Reconstruction-Manuscript.webp"
  bibtex: |
    @article{xie2021toward,
      title={Toward 3D Object Reconstruction from Stereo Images},
      author={Xie, Haozhe and
              Yao, Hongxun and
              Zhou, Shangchen and
              Zhang, Shengping and
              Tong, Xiaojun and
              Sun, Wenxiu},
      journal={Neurocomputing},
      volume={463},
      pages={444--453},
      doi={10.1016/j.neucom.2021.07.089},
      year={2021}
    }
links:
  - {label: "Paper", href: "https://arxiv.org/pdf/1910.08223", icon: "far fa-file-pdf"}
  - {label: "Code", href: "https://github.com/hzxie/Stereo-3D-Reconstruction", icon: "fab fa-github"}
datasets:
  - {label: "StereoShapeNet", href: "//gateway.infinitescript.com/?fileName=StereoShapeNet"}
---

**TL;DR:** This work reconstructs an object's 3D shape from a pair of stereo images by reasoning about bidirectional disparities and cross-view feature correspondences, and introduces StereoShapeNet, a benchmark of 1,052,976 stereo pairs rendered from ShapeNet.

![Teaser](/projects/Stereo-3D-Reconstruction/Stereo-3D-Reconstruction-Overview.webp)

## Abstract

Inferring the complete 3D shape of an object from an RGB image has shown impressive results, however, existing methods rely primarily on recognizing the most similar 3D model from the training set to solve the problem. These methods suffer from poor generalization and may lead to low-quality reconstructions for unseen objects. Nowadays, stereo cameras are pervasive in emerging devices such as dual-lens smartphones and robots, which enables the use of the two-view nature of stereo images to explore the 3D structure and thus improve the reconstruction performance. In this paper, we propose a new deep learning framework for reconstructing the 3D shape of an object from a pair of stereo images, which reasons about the 3D structure of the object by taking bidirectional disparities and feature correspondences between the two views into account. Besides, we present a large-scale synthetic benchmarking dataset, namely StereoShapeNet, containing 1,052,976 pairs of stereo images rendered from ShapeNet along with the corresponding bidirectional depth and disparity maps. Experimental results on the StereoShapeNet benchmark demonstrate that the proposed framework outperforms the state-of-the-art methods.
