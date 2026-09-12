---
title: Weighted Voxel
subtitle: 'A novel voxel representation for 3D reconstruction'
author: Haozhe Xie
type: project
date: 2018-02-03T03:54:00+00:00
featureImg: "/projects/Weighted-Voxel/Weighted-Voxel-Thumbnail.webp"
desc: "New voxel representation helps to recover shape details."
categories:
- Research
tags:
- 3D Reconstruction
- Voxel
paper:
  authors:
    - {name: "Haozhe Xie", url: "https://haozhexie.com/about/"}
    - {name: "Hongxun Yao", url: "https://vilab.hit.edu.cn/"}
    - {name: "Xiaoshuai Sun", url: "https://sites.google.com/view/xssun"}
    - {name: "Shangchen Zhou", url: "https://shangchenzhou.com/"}
    - {name: "Xiaojun Tong", url: "https://homepage.hit.edu.cn/tongxiaojun"}
  venue: "International Conference on Internet Multimedia Computing and Service"
  venueShort: "ICIMCS 2018"
  doi: "10.1145/3240876.3240888"
  ghRepo: "hzxie/Weighted-Voxel"
  manuscript: "/projects/Weighted-Voxel/Weighted-Voxel-Manuscript.webp"
  bibtex: |
    @inproceedings{xie2018weighted,
      title={Weighted Voxel: a novel voxel representation for 3D reconstruction},
      author={Xie, Haozhe and
              Yao, Hongxun and
              Sun, Xiaoshuai and
              Zhou, Shangchen and
              Tong, Xiaojun},
      booktitle={International Conference on Internet Multimedia Computing and Service (ICIMCS)},
      year={2018}
    }
links:
  - {label: "Paper", href: "https://dl.acm.org/doi/10.1145/3240876.3240888", icon: "far fa-file-pdf"}
  - {label: "Code", href: "https://github.com/hzxie/Weighted-Voxel", icon: "fab fa-github"}
---

**TL;DR:** Weighted Voxel replaces the zero-one occupancy grid with a richer voxel representation that retains structural information, improving reconstruction quality while taking less time to train.

![Teaser](/projects/Weighted-Voxel/Weighted-Voxel-Overview.webp)

## Abstract

3D reconstruction has been attracting increasing attention in the past few years. With the surge of deep neural networks, the performance of 3D reconstruction has been improved significantly. However, the voxel reconstructed by extant approaches usually contains lots of noise and leads to heavy computation. In this paper, we define a new voxel representation, named Weighted Voxel. It provides more abundant information, facilitating the subsequent learning and generalization steps. Unlike regular voxel which consists of zero-one, the proposed Weighted Voxel makes full use of the structure information of voxels. Experimental results demonstrate that Weighted Voxel not only performs better in reconstruction but also takes less time in training.

## Spotlight Video

{{< spotlight-video youtube="KiVwH22K780"
                    bilibili="cid=50544994&aid=29124014" >}}
