---
title: DynamicVLA
slug: dynamic-vla
author: Haozhe Xie
type: project
date: 2025-12-09T00:00:00+00:00
sidebar: false
featureImg: "/projects/DynamicVLA/DynamicVLA-Thumbnail.webp"
desc: "The first VLA model for dynamic object manipulation."
readingTime: 30
categories:
- Research
tags:
- VLA
- Robotics
- Physical Intelligence
---

#### DynamicVLA: A Vision-Language-Action Model for Dynamic Object Manipulation

[Haozhe Xie*](https://infinitescript.com), [Beichen Wen*](https://wenbc21.github.io/), Jiarui Zheng, [Zhaoxi Chen](https://frozenburning.github.io/), [Fangzhou Hong](https://hongfz16.github.io/), [Haiwen Diao](https://paranioar.github.io/), [Ziwei Liu](https://liuziwei7.github.io/)

S-Lab, Nanyang Technological University

{{< badge-link url="https://x.com/liuziwei7/status/2062412801403199700" icon="fas fa-award" label="CVPRW'26" value="Best Paper" gradient="135deg, #f5a623, #f76b1c" >}}
{{< badge-counter name="hzxie/DynamicVLA" >}}
{{< badge-arxiv id="2601.22153" >}}
{{< badge-github repo="hzxie/DynamicVLA" >}}
{{< badge-huggingface url="https://huggingface.co/datasets/hzxie/DOM" label="DOM Dataset" >}}

<br>

**TL;DR:** DynamicVLA enables open-ended dynamic object manipulation by pairing a compact 0.4B VLM with low-latency Continuous Inference and Latent-aware Action Streaming, evaluated at scale through the new DOM benchmark in both simulation and the real world.

{{< gallery width="col-md-6 col-lg-4" urls="/projects/DynamicVLA/Franka-Orange.webp,/projects/DynamicVLA/PiPER-Apple-Green.webp,/projects/DynamicVLA/PiPER-PingPong.webp,/projects/DynamicVLA/PiPER-FoodCan.webp,/projects/DynamicVLA/PiPER-Cola.webp,/projects/DynamicVLA/PiPER-Orange.webp,/projects/DynamicVLA/PiPER-Apple-Red.webp,/projects/DynamicVLA/Franka-Apple-Red.webp,/projects/DynamicVLA/Franka-Potato.webp,/projects/DynamicVLA/Franka-Jujube.webp,/projects/DynamicVLA/Franka-Lemon.webp,/projects/DynamicVLA/Franka-Avocado.webp" >}}

##### Highlights

![Teaser](/projects/DynamicVLA/DynamicVLA-Teaser.webp)

- **(a)** Current VLA models face perception–execution (P.E.) gaps and inter-chunk waiting, causing delayed reactions to dynamic objects.
- **(b)** DynamicVLA tackles these challenges with Latent-Aware Action Streaming and Continuous Inference, removing pauses and ensuring seamless action transitions for open-ended dynamic manipulation under high-speed motion.
- **(c)** The Dynamic Object Manipulation (DOM) benchmark, built from scratch, features 2.8K scenes and 206 objects for evaluating Perception, Interaction, and Generalization, while its auto data collection pipeline enables efficient gathering of 200K synthetic and 2K real-world episodes.

##### Comparison to the SOTA VLAs

###### Interaction

Prompt: *Pick up the rolling cylinder and place it onto the wooden block.*

{{% row class="text-center" %}}
{{% column class="col-xl-3 col-md-6" %}}
π 0.5 ❌
![Golf](/projects/DynamicVLA/CMP-Franka-Coffee-Pi05.webp)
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
![Golf](/projects/DynamicVLA/CMP-PiPER-Sesame-Pi05.webp)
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

###### Perception

Prompt: *Get hold of the moving tennis ball and position it into the paper bowl.*

{{% row class="text-center" %}}
{{% column class="col-xl-3 col-md-6" %}}
π 0.5 ❌
![Golf](/projects/DynamicVLA/CMP-Franka-Tennis-Pi05.webp)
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
![Golf](/projects/DynamicVLA/CMP-PiPER-Tennis-Pi05.webp)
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

###### Generalization

Prompt: *Grasp the rolling plastic bottle and put it into the wooden box.*

{{% row class="text-center" %}}
{{% column class="col-xl-3 col-md-6" %}}
π 0.5 ❌
![Golf](/projects/DynamicVLA/CMP-Franka-Plastic-Pi05.webp)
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
![Golf](/projects/DynamicVLA/CMP-PiPER-Golf-Pi05.webp)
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

##### Spotlight Video

{{< youtube NmJnHcI04_Q >}}

---

{{% row %}}
{{% column class="col-xl-3 col-lg-4 col-md-5" %}}
![Manuscript](/projects/DynamicVLA/DynamicVLA-Manuscript.webp)
{{% /column %}}
{{% column class="col-xl-9 col-lg-8 col-md-7" %}}
- [Paper](https://arxiv.org/pdf/2601.22153)
- [Source Code](https://github.com/hzxie/Dynamic-VLA)
- [DOM Dataset](https://huggingface.co/datasets/hzxie/DOM)

**Citation**

```
@journal{xie2026dynamicvla,
  title     = {{DynamicVLA:} A Vision-Language-Action Model for Dynamic Object Manipulation},
  author    = {Xie, Haozhe and 
               Wen, Beichen and 
               Zheng, Jiarui and 
               Chen, Zhaoxi and 
               Hong, Fangzhou and 
               Diao, Haiwen and 
               Liu, Ziwei},
  journal   = {arXiv 2601.22153},
  year      = {2026}
}
```

{{% /column %}}
{{% /row %}}

##### Acknowledgments

We thank Prof. David Hsu (NUS) and Prof. Shengping Zhang (HIT) for their support and for providing access to the Franka Emika Panda robot utilized in this work.
This work was supported by the Singapore Ministry of Education under its Academic Research Fund Tier 2 (MOE-T2EP20221-0012, MOE-T2EP20223-0002), and by cash and in-kind contributions from NTU S-Lab and industry partner(s).

<script>
    let iframe = $('iframe', $('#spotlight-video').next('div')),
        fallback = setTimeout(function() {
            $(iframe).attr(
                'src',
                'https://player.bilibili.com/player.html?aid=115994349541472&cid=35749039744&page=1&as_wide=1&high_quality=1&danmaku=0'
            )
        }, 3000)

    $(iframe).on('load', function() {
        clearTimeout(fallback)
    })
</script>
