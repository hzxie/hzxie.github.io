---
title: RMNet
author: Haozhe Xie
type: project
date: 2021-03-06T16:32:00+00:00
featureImg: "/projects/RMNet/RMNet-Thumbnail.jpg"
desc: "Separate foreground objects from the background of a video."
readingTime: 30
sidebar: true
categories:
- Research
tags:
- Video Segmentation
---

#### Efficient Regional Memory Network for Video Object Segmentation

Haozhe Xie, Hongxun Yao, Shangchen Zhou, Shengping Zhang, Wenxiu Sun

[![arXiv nofancybox](https://img.shields.io/badge/arXiv-2103.12934-b31b1b.svg)](https://arxiv.org/abs/2103.12934)
[![GitHub nofancybox](https://img.shields.io/github/stars/hzxie/RMNet?style=social)](https://github.com/hzxie/RMNet)

![Teaser](/projects/RMNet/RMNet-Overview.jpg)

##### Abstract

Recently, several Space-Time Memory based networks have shown that the object cues (e.g. video frames as well as the segmented object masks) from the past frames are useful for segmenting objects in the current frame. However, these methods exploit the information from the memory by global-to-global matching between the current and past frames, which lead to mismatching to similar objects and high computational complexity. To address these problems, we propose a novel local-to-local matching solution for semi-supervised VOS, namely Regional Memory Network (RMNet). In RMNet, the precise regional memory is constructed by memorizing local regions where the target objects appear in the past frames. For the current query frame, the query regions are tracked and predicted based on the optical flow estimated from the previous frame. The proposed local-to-local matching effectively alleviates the ambiguity of similar objects in both memory and query frames, which allows the information to be passed from the regional memory to the query region efficiently and effectively. Experimental results indicate that the proposed RMNet performs favorably against state-of-the-art methods on the DAVIS and YouTube-VOS datasets.

---

{{% row %}}
{{% column class="col-xl-3 col-lg-4 col-md-5" %}}
![Manuscript](/projects/RMNet/RMNet-Manuscript.jpg)
{{% /column %}}
{{% column class="col-xl-9 col-lg-8 col-md-7" %}}
- [Paper](https://arxiv.org/pdf/2103.12934.pdf)
- [Poster](//cdn.infinitescript.com/haozhexie/RMNet-Poster.pdf)
- [Source Code](https://github.com/hzxie/RMNet)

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

{{< youtube ZlohbQbh_ec >}}

<script>
    let iframe = $('iframe', $('#spotlight-video').next('div')),
        fallback = setTimeout(function() {
            $(iframe).attr(
                'src',
                'https://player.bilibili.com/player.html?cid=328884929&aid=205340435&page=1&as_wide=1&high_quality=1&danmaku=0'
            )
        }, 3000)

    $(iframe).on('load', function() {
        clearTimeout(fallback)
    })
</script>

##### License

This project is open sourced under MIT license.
