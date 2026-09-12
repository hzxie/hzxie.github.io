---
title: Pix2Vox
subtitle: 'Context-aware 3D Reconstruction from Single and Multi-view Images'
author: Haozhe Xie
type: project
date: 2019-04-30T14:58:00+00:00
featureImg: "/projects/Pix2Vox/Pix2Vox-Thumbnail.webp"
desc: "Reconstruct the 3D shape of an object from one or more images."
categories:
- Research
tags:
- 3D Reconstruction
- Voxel
- Context-aware Fusion
paper:
  authors:
    - {name: "Haozhe Xie", url: "https://haozhexie.com/about/"}
    - {name: "Hongxun Yao", url: "https://vilab.hit.edu.cn/"}
    - {name: "Xiaoshuai Sun", url: "https://sites.google.com/view/xssun"}
    - {name: "Shangchen Zhou", url: "https://shangchenzhou.com/"}
    - {name: "Shengping Zhang", url: "https://spzhang.wordpress.com/"}
  venue: "IEEE/CVF International Conference on Computer Vision"
  venueShort: "ICCV 2019"
  doi: "10.1109/ICCV.2019.00278"
  arxiv: "1901.11153"
  ghRepo: "hzxie/Pix2Vox"
  manuscript: "/projects/Pix2Vox/Pix2Vox-Manuscript.webp"
  bibtex: |
    @inproceedings{xie2019pix2vox,
      title={Pix2Vox: Context-aware 3D Reconstruction from Single and Multi-view Images},
      author={Xie, Haozhe and
              Yao, Hongxun and
              Sun, Xiaoshuai and
              Zhou, Shangchen and
              Zhang, Shengping},
      booktitle={ICCV},
      year={2019}
    }
links:
  - {label: "Paper", href: "https://arxiv.org/pdf/1901.11153.pdf", icon: "far fa-file-pdf"}
  - {label: "Poster", href: "//gateway.infinitescript.com?f=Pix2Vox-Poster.pdf", icon: "far fa-image"}
  - {label: "Code", href: "https://github.com/hzxie/Pix2Vox", icon: "fab fa-github"}
---

**TL;DR:** Pix2Vox reconstructs an object's 3D shape from single-view or multi-view images, using a context-aware fusion module that selects the best-reconstructed parts across views to produce order-invariant results 24 times faster than 3D-R2N2.

![Teaser](/projects/Pix2Vox/Pix2Vox-Overview.webp)

## Abstract

Recovering the 3D representation of an object from single-view or multi-view RGB images by deep neural networks has attracted increasing attention in the past few years. Several mainstream works (e.g., 3D-R2N2) use recurrent neural networks (RNNs) to fuse multiple feature maps extracted from input images sequentially. However, when given the same set of input images with different orders, RNN-based approaches are unable to produce consistent reconstruction results. Moreover, due to long-term memory loss, RNNs cannot fully exploit input images to refine reconstruction results. To solve these problems, we propose a novel framework for single-view and multi-view 3D reconstruction, named Pix2Vox. By using a well-designed encoder-decoder, it generates a coarse 3D volume from each input image. Then, a context-aware fusion module is introduced to adaptively select high-quality reconstructions for each part (e.g., table legs) from different coarse 3D volumes to obtain a fused 3D volume. Finally, a refiner further refines the fused 3D volume to generate the final output. Experimental results on the ShapeNet and Pix3D benchmarks indicate that the proposed Pix2Vox outperforms state-of-the-arts by a large margin. Furthermore, the proposed method is 24 times faster than 3D-R2N2 in terms of backward inference time. The experiments on ShapeNet unseen 3D categories have shown the superior generalization abilities of our method.

## Spotlight Video

{{< spotlight-video youtube="2cOwdcqgZ3c"
                    bilibili="cid=131658107&aid=76974436" >}}

## Gallery

Click the images below to show the corresponding reconstruction result.

{{< voxel-viewer objects="6373c7a17a41666219fb4103277a6b93,fa82aea8b5bba300bfcbc2500b754575,7731182b7b8702bb357be8fc4a9ec12a,70f1f85d47c970bb78dd615a59de5f05,7336bffce72ea58b90baeef8ba5b93e5,4e664dae1bafe49f19fb4103277a6b93,c945a7c777676cb014bc7794148ca0b9,346d1a548be65182a67ac8a08d7e171" >}}
