---
title: CityDreamer
subtitle: 'Compositional Generative Model of Unbounded 3D Cities'
slug: city-dreamer
author: Haozhe Xie
type: project
date: 2023-09-01T08:00:00+00:00
featureImg: "/projects/CityDreamer/CityDreamer-Thumbnail.webp"
desc: "Unbounded 3D city generation learned from image collections."
categories:
- Research
tags:
- 3D Generation
- City Generation
- NeRF
- AIGC
repo: "hzxie/CityDreamer"
counter: "hzxie/CityDreamer"
logo: "/projects/CityDreamer/CityDreamer-Logo.webp"
paper:
  authors:
    - {name: "Haozhe Xie", url: "https://haozhexie.com/about/"}
    - {name: "Zhaoxi Chen", url: "https://frozenburning.github.io/"}
    - {name: "Fangzhou Hong", url: "https://hongfz16.github.io/"}
    - {name: "Ziwei Liu", url: "https://liuziwei7.github.io/"}
  affiliation: "S-Lab, Nanyang Technological University"
  venue: "IEEE/CVF Conference on Computer Vision and Pattern Recognition"
  venueShort: "CVPR 2024"
  doi: "10.1109/CVPR52733.2024.00923"
  arxiv: "2309.00610"
  manuscript: "/projects/CityDreamer/CityDreamer-Manuscript.webp"
  bibtex: |
    @inproceedings{xie2024citydreamer,
      title     = {City{D}reamer: Compositional Generative Model of Unbounded 3{D} Cities},
      author    = {Xie, Haozhe and
                   Chen, Zhaoxi and
                   Hong, Fangzhou and
                   Liu, Ziwei},
      booktitle = {CVPR},
      year      = {2024}
    }
links:
  - {label: "Paper", href: "https://arxiv.org/pdf/2309.00610", icon: "far fa-file-pdf"}
  - {label: "Poster", href: "https://cvpr.thecvf.com/media/PosterPDFs/CVPR%202024/29266.png", icon: "far fa-image"}
  - {label: "Slides", href: "//gateway.infinitescript.com?f=CityDreamer-Slides.pdf", icon: "far fa-file-powerpoint"}
  - {label: "Code", href: "https://github.com/hzxie/city-dreamer", icon: "fab fa-github"}
  - {label: "Demo", href: "https://huggingface.co/spaces/hzxie/city-dreamer", icon: "fas fa-rocket"}
datasets:
  - {label: "OSM", href: "https://gateway.infinitescript.com/s/OSM"}
  - {label: "Google Earth", href: "https://gateway.infinitescript.com/s/GoogleEarth"}
related:
  - "gaussian-city.md"
  - "city-dreamer-4d.md"
---

**TL;DR:** CityDreamer learns to generate unbounded 3D cities from Google Earth imagery and OpenStreetMap.
<br>

![Teaser](/projects/CityDreamer/CityDreamer-Teaser.webp)

## Abstract

In recent years, extensive research has focused on 3D natural scene generation, but the domain of 3D city generation has not received as much exploration. This is due to the greater challenges posed by 3D city generation, mainly because humans are more sensitive to structural distortions in urban environments. Additionally, generating 3D cities is more complex than 3D natural scenes since buildings, as objects of the same class, exhibit a wider range of appearances compared to the relatively consistent appearance of objects like trees in natural scenes. To address these challenges, we propose CityDreamer, a compositional generative model designed specifically for unbounded 3D cities, which separates the generation of building instances from other background objects, such as roads, green lands, and water areas, into distinct modules. Furthermore, we construct two datasets, OSM and GoogleEarth, containing a vast amount of real-world city imagery to enhance the realism of the generated 3D cities both in their layout and appearance. Through extensive experiments, CityDreamer has proven its superiority over state-of-the-art methods in generating a wide range of lifelike 3D cities.

## Gallery

{{% row %}}
{{% column class="col-md-6" %}}
{{< wistia rs9ybe9nky >}}
{{% /column %}}
{{% column class="col-md-6" %}}
{{< wistia tyufgg3qx9 >}}
{{% /column %}}
{{% /row %}}

## Spotlight Video

{{< spotlight-video youtube="te4zinLTYz0"
                    bilibili="cid=1463529315&aid=1351600508" >}}
