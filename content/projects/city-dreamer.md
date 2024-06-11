---
title: City Dreamer
author: Haozhe Xie
type: project
date: 2023-09-01T08:00:00+00:00
sidebar: false
featureImg: "/projects/CityDreamer/CityDreamer-Thumbnail.jpg"
desc: "Unbounded 3D city generation learned from image collections."
readingTime: 30
categories:
- Research
tags:
- 3D Generation
- City Generation
- NeRF
---

{{% row %}}
{{% column class="col-lg-10 col-md-9 col-8" %}}
#### CityDreamer: Compositional Generative Model of Unbounded 3D Cities

[Haozhe Xie](https://infinitescript.com), [Zhaoxi Chen](https://frozenburning.github.io/), [Fangzhou Hong](https://hongfz16.github.io/), [Ziwei Liu](https://liuziwei7.github.io/)

S-Lab, Nanyang Technological University

![Counter nofancybox](https://api.infinitescript.com/badgen/count?name=hzxie/CityDreamer)
[![arXiv nofancybox](https://img.shields.io/badge/arXiv-2309.00610-b31b1b.svg)](https://arxiv.org/abs/2309.00610)
[![HuggingFace nofancybox](https://img.shields.io/badge/%F0%9F%A4%97-Hugging%20Face-orange)](https://huggingface.co/spaces/hzxie/city-dreamer)
[![GitHub nofancybox](https://img.shields.io/github/stars/hzxie/city-dreamer?style=social)](https://github.com/hzxie/City-Dreamer)
{{% /column %}}
{{% column class="col-lg-2 col-md-3 col-4" %}}
![CityDreamer Logo nofancybox](/projects/CityDreamer/CityDreamer-Logo.png)
{{% /column %}}
{{% /row %}}

<br>

**TL;DR:** CityDreamer learns to generate unbounded 3D cities from Google Earth imagery and OpenStreetMap.
<br>

{{% row %}}
{{% column class="col-xl-10 col-lg-12 text-center" %}}
![Teaser](/projects/CityDreamer/CityDreamer-Teaser.jpg)
{{% /column %}}
{{% /row %}}

##### Abstract

In recent years, extensive research has focused on 3D natural scene generation, but the domain of 3D city generation has not received as much exploration. This is due to the greater challenges posed by 3D city generation, mainly because humans are more sensitive to structural distortions in urban environments. Additionally, generating 3D cities is more complex than 3D natural scenes since buildings, as objects of the same class, exhibit a wider range of appearances compared to the relatively consistent appearance of objects like trees in natural scenes. To address these challenges, we propose CityDreamer, a compositional generative model designed specifically for unbounded 3D cities, which separates the generation of building instances from other background objects, such as roads, green lands, and water areas, into distinct modules. Furthermore, we construct two datasets, OSM and GoogleEarth, containing a vast amount of real-world city imagery to enhance the realism of the generated 3D cities both in their layout and appearance. Through extensive experiments, CityDreamer has proven its superiority over state-of-the-art methods in generating a wide range of lifelike 3D cities.

---

{{% row %}}
{{% column class="col-xl-3 col-lg-4 col-md-5" %}}
![Manuscript](/projects/CityDreamer/CityDreamer-Manuscript.jpg)
{{% /column %}}
{{% column class="col-xl-9 col-lg-8 col-md-7" %}}
- [Paper](https://arxiv.org/pdf/2309.00610)
- [Poster](https://cvpr.thecvf.com/media/PosterPDFs/CVPR%202024/29266.png)
- [Source Code](https://github.com/hzxie/city-dreamer)
- [Hugging Face](https://huggingface.co/spaces/hzxie/city-dreamer)
- [OSM Dataset](https://gateway.infinitescript.com/s/OSM) | [Google Earth Dataset](https://gateway.infinitescript.com/s/GoogleEarth)

**Citation**

```
@inproceedings{xie2024citydreamer,
  title     = {City{D}reamer: Compositional Generative Model of Unbounded 3{D} Cities},
  author    = {Xie, Haozhe and 
               Chen, Zhaoxi and 
               Hong, Fangzhou and 
               Liu, Ziwei},
  booktitle = {CVPR},
  year      = {2024}
}
```

{{% /column %}}
{{% /row %}}

##### Gallery

{{% row %}}
{{% column class="col-md-6" %}}
{{< video src="/projects/CityDreamer/CityDreamer-Example1.mp4" >}}
{{% /column %}}
{{% column class="col-md-6" %}}
{{< video src="/projects/CityDreamer/CityDreamer-Example2.mp4" >}}
{{% /column %}}
{{% /row %}}

##### Spotlight Video

{{< youtube te4zinLTYz0 >}}

<script>
    let fallback = setTimeout(function() {
        $("iframe[title='YouTube Video']").attr(
            'src',
            'https://player.bilibili.com/player.html?cid=1463529315&aid=1351600508&page=1&as_wide=1&high_quality=1&danmaku=0'
        )
    }, 3000)
    $("iframe[title='YouTube Video']").on('load', function() {
        clearTimeout(fallback)
    })
</script>

##### Follow-up Papers

- [GaussianCity: Generative Gaussian Splatting for Unbounded 3D City Generation]({{<ref gaussian-city.md>}})

##### Acknowledgments

This study is supported by the Ministry of Education, Singapore, under its MOE AcRF Tier 2 (MOE-T2EP20221-0012), NTU NAP, and under the RIE2020 Industry Alignment Fund – Industry Collaboration Projects (IAF-ICP) Funding Initiative, as well as cash and in-kind contribution from the industry partner(s).

{{< clustrmaps hide="true" >}}
