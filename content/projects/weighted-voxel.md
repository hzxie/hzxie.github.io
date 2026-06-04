---
title: Weighted Voxel
author: Haozhe Xie
type: project
date: 2018-02-03T03:54:00+00:00
featureImg: "/projects/Weighted-Voxel/Weighted-Voxel-Thumbnail.webp"
desc: "New voxel representation helps to recover shape details."
readingTime: 15
sidebar: true
categories:
- Research
tags:
- 3D Reconstruction
- Voxel
---

#### Weighted Voxel: a novel voxel representation for 3D reconstruction

Haozhe Xie, Hongxun Yao, Xiaoshuai Sun, Shangchen Zhou, Xiaojun Tong

![Teaser](/projects/Weighted-Voxel/Weighted-Voxel-Overview.webp)

##### Abstract

3D reconstruction has been attracting increasing attention in the past few years. With the surge of deep neural networks, the performance of 3D reconstruction has been improved significantly. However, the voxel reconstructed by extant approaches usually contains lots of noise and leads to heavy computation. In this paper, we define a new voxel representation, named Weighted Voxel. It provides more abundant information, facilitating the subsequent learning and generalization steps. Unlike regular voxel which consists of zero-one, the proposed Weighted Voxel makes full use of the structure information of voxels. Experimental results demonstrate that Weighted Voxel not only performs better in reconstruction but also takes less time in training.

---

{{% row %}}
{{% column class="col-xl-3 col-lg-4 col-md-5" %}}
![Manuscript](/projects/Weighted-Voxel/Weighted-Voxel-Manuscript.webp)
{{% /column %}}
{{% column class="col-xl-9 col-lg-8 col-md-7" %}}
- [Paper](https://dl.acm.org/doi/10.1145/3240876.3240888)
- [Source Code](https://github.com/hzxie/Weighted-Voxel)

**Citation**

```
@inproceedings{xie2018weighted,
  title={Weighted Voxel: a novel voxel representation for 3D reconstruction},
  author={Xie, Haozhe and Yao, Hongxun and Sun, Xiaoshuai and Zhou, Shangchen and Tong, Xiaojun},
  booktitle={International Conference on Internet Multimedia Computing and Service (ICIMCS)},
  year={2018}
}
```
{{% /column %}}
{{% /row %}}

##### Spotlight Video

{{< youtube KiVwH22K780 >}}

<script>
    let iframe = $('iframe', $('#spotlight-video').next('div')),
        fallback = setTimeout(function() {
            $(iframe).attr(
                'src',
                'https://player.bilibili.com/player.html?cid=50544994&aid=29124014&page=1&as_wide=1&high_quality=1&danmaku=0'
            )
        }, 3000)

    $(iframe).on('load', function() {
        clearTimeout(fallback)
    })
</script>

##### License

This project is open sourced under MIT license.
