---
title: DynamicVLA
subtitle: 'A Vision-Language-Action Model for Dynamic Object Manipulation'
slug: dynamic-vla
author: Haozhe Xie
type: project
date: 2026-01-09T00:00:00+00:00
featureImg: "/projects/DynamicVLA/DynamicVLA-Thumbnail.webp"
desc: "The first VLA model for dynamic object manipulation."
categories:
- Research
tags:
- VLA
- Robotics
- Physical Intelligence
repo: "hzxie/DynamicVLA"
counter: "hzxie/DynamicVLA"
logo: "/projects/DynamicVLA/DynamicVLA-Logo.webp"
award: {label: "CVPRW'26 Best Paper", href: "https://x.com/liuziwei7/status/2062412801403199700"}
paper:
  authors:
    - {name: "Haozhe Xie", url: "https://haozhexie.com/about/", equal: true}
    - {name: "Beichen Wen", url: "https://wenbc21.github.io/", equal: true}
    - {name: "Jiarui Zheng"}
    - {name: "Zhaoxi Chen", url: "https://frozenburning.github.io/"}
    - {name: "Fangzhou Hong", url: "https://hongfz16.github.io/"}
    - {name: "Haiwen Diao", url: "https://paranioar.github.io/"}
    - {name: "Ziwei Liu", url: "https://liuziwei7.github.io/"}
  affiliation: "S-Lab, Nanyang Technological University"
  venue: "The Fortieth Annual Conference on Neural Information Processing Systems"
  venueShort: "NeurIPS 2026"
  arxiv: "2601.22153"
  manuscript: "/projects/DynamicVLA/DynamicVLA-Manuscript.webp"
  bibtex: |
    @inproceedings{xie2026dynamicvla,
      title     = {{DynamicVLA:} A Vision-Language-Action Model for Dynamic Object Manipulation},
      author    = {Xie, Haozhe and
                   Wen, Beichen and
                   Zheng, Jiarui and
                   Chen, Zhaoxi and
                   Hong, Fangzhou and
                   Diao, Haiwen and
                   Liu, Ziwei},
      booktitle = {NeurIPS},
      year      = {2026}
    }
links:
  - {label: "Paper", href: "https://arxiv.org/pdf/2601.22153", icon: "far fa-file-pdf"}
  - {label: "Poster", href: "https://neurips.cc/media/PosterPDFs/NeurIPS%202026/156061.png", icon: "far fa-image"}
  - {label: "Slides", href: "//gateway.infinitescript.com?f=DynamicVLA-Slides.pdf", icon: "far fa-file-powerpoint"}
  - {label: "Code", href: "https://github.com/hzxie/DynamicVLA", icon: "fab fa-github"}
datasets:
  - {label: "DOM Benchmark", href: "https://huggingface.co/datasets/hzxie/DOM"}
---

**TL;DR:** DynamicVLA enables open-ended dynamic object manipulation by pairing a compact 0.4B VLM with low-latency Continuous Inference and Latent-aware Action Streaming, evaluated at scale through the new DOM benchmark in both simulation and the real world.

{{< gallery width="col-md-6 col-lg-4" urls="/projects/DynamicVLA/Franka-Orange.webp,/projects/DynamicVLA/PiPER-Apple-Green.webp,/projects/DynamicVLA/PiPER-PingPong.webp,/projects/DynamicVLA/PiPER-FoodCan.webp,/projects/DynamicVLA/PiPER-Cola.webp,/projects/DynamicVLA/PiPER-Orange.webp,/projects/DynamicVLA/PiPER-Apple-Red.webp,/projects/DynamicVLA/Franka-Apple-Red.webp,/projects/DynamicVLA/Franka-Potato.webp,/projects/DynamicVLA/Franka-Jujube.webp,/projects/DynamicVLA/Franka-Lemon.webp,/projects/DynamicVLA/Franka-Avocado.webp" >}}

## Highlights

![Teaser](/projects/DynamicVLA/DynamicVLA-Teaser.webp)

- **(a)** Current VLA models face perception–execution (P.E.) gaps and inter-chunk waiting, causing delayed reactions to dynamic objects.
- **(b)** DynamicVLA tackles these challenges with Latent-Aware Action Streaming and Continuous Inference, removing pauses and ensuring seamless action transitions for open-ended dynamic manipulation under high-speed motion.
- **(c)** The Dynamic Object Manipulation (DOM) benchmark, built from scratch, features 2.8K scenes and 206 objects for evaluating Perception, Interaction, and Generalization, while its auto data collection pipeline enables efficient gathering of 200K synthetic and 2K real-world episodes.

## Comparison to the SOTA VLAs

### Interaction

Prompt: *Pick up the rolling cylinder and place it onto the wooden block.*

{{% row class="text-center" %}}
{{% column class="col-xl-3 col-md-6" %}}
π 0.5 ❌
![π 0.5](/projects/DynamicVLA/CMP-Franka-Coffee-Pi05.webp)
{{% /column %}}
{{% column class="col-xl-3 col-md-6" %}}
SmolVLA ❌
![SmolVLA](/projects/DynamicVLA/CMP-Franka-Coffee-SmolVLA.webp)
{{% /column %}}
{{% column class="col-xl-3 col-md-6" %}}
VLASH ❌
![VLASH](/projects/DynamicVLA/CMP-Franka-Coffee-VLASH.webp)
{{% /column %}}
{{% column class="col-xl-3 col-md-6" %}}
DynamicVLA ✅
![DynamicVLA](/projects/DynamicVLA/CMP-Franka-Coffee-Ours.webp)
{{% /column %}}
{{% /row %}}

Prompt: *Grasp the rolling roasted sesame container and place it onto the blue frisbee.*

{{% row class="text-center" %}}
{{% column class="col-xl-3 col-md-6" %}}
π 0.5 ❌
![π 0.5](/projects/DynamicVLA/CMP-PiPER-Sesame-Pi05.webp)
{{% /column %}}
{{% column class="col-xl-3 col-md-6" %}}
SmolVLA ❌
![SmolVLA](/projects/DynamicVLA/CMP-PiPER-Sesame-SmolVLA.webp)
{{% /column %}}
{{% column class="col-xl-3 col-md-6" %}}
VLASH ❌
![VLASH](/projects/DynamicVLA/CMP-PiPER-Sesame-VLASH.webp)
{{% /column %}}
{{% column class="col-xl-3 col-md-6" %}}
DynamicVLA ✅
![DynamicVLA](/projects/DynamicVLA/CMP-PiPER-Sesame-Ours.webp)
{{% /column %}}
{{% /row %}}

### Perception

Prompt: *Get hold of the moving tennis ball and position it into the paper bowl.*

{{% row class="text-center" %}}
{{% column class="col-xl-3 col-md-6" %}}
π 0.5 ❌
![π 0.5](/projects/DynamicVLA/CMP-Franka-Tennis-Pi05.webp)
{{% /column %}}
{{% column class="col-xl-3 col-md-6" %}}
SmolVLA ❌
![SmolVLA](/projects/DynamicVLA/CMP-Franka-Tennis-SmolVLA.webp)
{{% /column %}}
{{% column class="col-xl-3 col-md-6" %}}
VLASH ❌
![VLASH](/projects/DynamicVLA/CMP-Franka-Tennis-VLASH.webp)
{{% /column %}}
{{% column class="col-xl-3 col-md-6" %}}
DynamicVLA ✅
![DynamicVLA](/projects/DynamicVLA/CMP-Franka-Tennis-Ours.webp)
{{% /column %}}
{{% /row %}}

Prompt: *Catch the rolling tennis ball and set it within the blue-taped area.*

{{% row class="text-center" %}}
{{% column class="col-xl-3 col-md-6" %}}
π 0.5 ❌
![π 0.5](/projects/DynamicVLA/CMP-PiPER-Tennis-Pi05.webp)
{{% /column %}}
{{% column class="col-xl-3 col-md-6" %}}
SmolVLA ❌
![SmolVLA](/projects/DynamicVLA/CMP-PiPER-Tennis-SmolVLA.webp)
{{% /column %}}
{{% column class="col-xl-3 col-md-6" %}}
VLASH ❌
![VLASH](/projects/DynamicVLA/CMP-PiPER-Tennis-VLASH.webp)
{{% /column %}}
{{% column class="col-xl-3 col-md-6" %}}
DynamicVLA ✅
![DynamicVLA](/projects/DynamicVLA/CMP-PiPER-Tennis-Ours.webp)
{{% /column %}}
{{% /row %}}

### Generalization

Prompt: *Grasp the rolling plastic bottle and put it into the wooden box.*

{{% row class="text-center" %}}
{{% column class="col-xl-3 col-md-6" %}}
π 0.5 ❌
![π 0.5](/projects/DynamicVLA/CMP-Franka-Plastic-Pi05.webp)
{{% /column %}}
{{% column class="col-xl-3 col-md-6" %}}
SmolVLA ❌
![SmolVLA](/projects/DynamicVLA/CMP-Franka-Plastic-SmolVLA.webp)
{{% /column %}}
{{% column class="col-xl-3 col-md-6" %}}
VLASH ❌
![VLASH](/projects/DynamicVLA/CMP-Franka-Plastic-VLASH.webp)
{{% /column %}}
{{% column class="col-xl-3 col-md-6" %}}
DynamicVLA ✅
![DynamicVLA](/projects/DynamicVLA/CMP-Franka-Plastic-Ours.webp)
{{% /column %}}
{{% /row %}}

Prompt: *Pick up the white golf ball and position it inside the red-taped area.*

{{% row class="text-center" %}}
{{% column class="col-xl-3 col-md-6" %}}
π 0.5 ❌
![π 0.5](/projects/DynamicVLA/CMP-PiPER-Golf-Pi05.webp)
{{% /column %}}
{{% column class="col-xl-3 col-md-6" %}}
SmolVLA ❌
![SmolVLA](/projects/DynamicVLA/CMP-PiPER-Golf-SmolVLA.webp)
{{% /column %}}
{{% column class="col-xl-3 col-md-6" %}}
VLASH ❌
![VLASH](/projects/DynamicVLA/CMP-PiPER-Golf-VLASH.webp)
{{% /column %}}
{{% column class="col-xl-3 col-md-6" %}}
DynamicVLA ✅
![DynamicVLA](/projects/DynamicVLA/CMP-PiPER-Golf-Ours.webp)
{{% /column %}}
{{% /row %}}

## Spotlight Video

{{< spotlight-video youtube="NmJnHcI04_Q"
                    bilibili="aid=115994349541472&cid=35749039744" >}}
