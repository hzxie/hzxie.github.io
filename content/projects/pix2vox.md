---
title: Pix2Vox
author: Haozhe Xie
type: project
date: 2019-04-30T14:58:00+00:00
featureImg: "/projects/Pix2Vox/Pix2Vox-Thumbnail.png"
desc: "Reconstruct the 3D shape of an object from one or more images."
readingTime: 30
sidebar: true
categories:
- Research
tags:
- 3D Reconstruction
- Voxel
- Context-aware Fusion
---

#### Pix2Vox: Context-aware 3D Reconstruction from Single and Multi-view Images

Haozhe Xie, Hongxun Yao, Xiaoshuai Sun, Shangchen Zhou, Shengping Zhang, Wenxiu Sun

[![arXiv nofancybox](https://img.shields.io/badge/arXiv-1901.11153-b31b1b.svg)](https://arxiv.org/abs/1901.11153)
[![GitHub nofancybox](https://img.shields.io/github/stars/hzxie/Pix2Vox?style=social)](https://github.com/hzxie/Pix2Vox)

![Teaser](/projects/Pix2Vox/Pix2Vox-Overview.jpg)

##### Abstract

Recovering the 3D representation of an object from single-view or multi-view RGB images by deep neural networks has attracted increasing attention in the past few years. Several mainstream works (e.g., 3D-R2N2) use recurrent neural networks (RNNs) to fuse multiple feature maps extracted from input images sequentially. However, when given the same set of input images with different orders, RNN-based approaches are unable to produce consistent reconstruction results. Moreover, due to long-term memory loss, RNNs cannot fully exploit input images to refine reconstruction results. To solve these problems, we propose a novel framework for single-view and multi-view 3D reconstruction, named Pix2Vox. By using a well-designed encoder-decoder, it generates a coarse 3D volume from each input image. Then, a context-aware fusion module is introduced to adaptively select high-quality reconstructions for each part (e.g., table legs) from different coarse 3D volumes to obtain a fused 3D volume. Finally, a refiner further refines the fused 3D volume to generate the final output. Experimental results on the ShapeNet and Pix3D benchmarks indicate that the proposed Pix2Vox outperforms state-of-the-arts by a large margin. Furthermore, the proposed method is 24 times faster than 3D-R2N2 in terms of backward inference time. The experiments on ShapeNet unseen 3D categories have shown the superior generalization abilities of our method.

---

{{% row %}}
{{% column class="col-xl-3 col-lg-4 col-md-5" %}}
![Manuscript](/projects/Pix2Vox/Pix2Vox-Manuscript.jpg)
{{% /column %}}
{{% column class="col-xl-9 col-lg-8 col-md-7" %}}
- [Paper](https://arxiv.org/pdf/1901.11153.pdf)
- [Poster](//cdn.infinitescript.com/haozhexie/Pix2Vox-Poster.pdf)
- [Source Code](https://github.com/hzxie/Pix2Vox)

**Citation**

```
@inproceedings{xie2019pix2vox,
  title={Pix2Vox: Context-aware 3D Reconstruction from Single and Multi-view Images},
  author={Xie, Haozhe and Yao, Hongxun and Sun, Xiaoshuai and Zhou, Shangchen and Zhang, Shengping},
  booktitle={ICCV},
  year={2019}
}
```
{{% /column %}}
{{% /row %}}

##### Spotlight Video

{{< youtube 2cOwdcqgZ3c >}}

<script>
    let iframe = $('iframe', $('#spotlight-video').next('div')),
        fallback = setTimeout(function() {
            $(iframe).attr(
                'src',
                'https://player.bilibili.com/player.html?cid=131658107&aid=76974436&page=1&as_wide=1&high_quality=1&danmaku=0'
            )
        }, 3000)

    $(iframe).on('load', function() {
        clearTimeout(fallback)
    })
</script>

##### Gallary

Click the images below to show the corresponding reconstruction result.

<style type="text/css">
#renderings ul { overflow-x: auto; white-space: nowrap }
#renderings ul::-webkit-scrollbar { height: 10px }
#renderings ul::-webkit-scrollbar-thumb { background-color: #9e9e9e; border-radius: 10px; color: #212121; -webkit-box-shadow: inset 0 0 2px rgba(0,0,0,.3) }
#renderings ul::::-webkit-scrollbar-track { visibility: hidden }
#renderings img { border: 1px solid #ccc; border-radius: 4px }
#renderings img.active { border: 1px solid #f15a23 }
</style>
<div id="renderings">
    <ul class="list-inline">
        <li class="list-inline-item"><img decoding="async" data-value="6373c7a17a41666219fb4103277a6b93" src="/projects/Pix2Vox/3D-Objects/6373c7a17a41666219fb4103277a6b93.png" alt="Rendering"/></li>
        <li class="list-inline-item"><img decoding="async" data-value="fa82aea8b5bba300bfcbc2500b754575" src="/projects/Pix2Vox/3D-Objects/fa82aea8b5bba300bfcbc2500b754575.png" alt="Rendering"/></li>
        <li class="list-inline-item"><img decoding="async" data-value="7731182b7b8702bb357be8fc4a9ec12a" src="/projects/Pix2Vox/3D-Objects/7731182b7b8702bb357be8fc4a9ec12a.png" alt="Rendering"/></li>
        <li class="list-inline-item"><img decoding="async" data-value="70f1f85d47c970bb78dd615a59de5f05" src="/projects/Pix2Vox/3D-Objects/70f1f85d47c970bb78dd615a59de5f05.png" alt="Rendering"/></li>
        <li class="list-inline-item"><img decoding="async" data-value="7336bffce72ea58b90baeef8ba5b93e5" src="/projects/Pix2Vox/3D-Objects/7336bffce72ea58b90baeef8ba5b93e5.png" alt="Rendering"/></li>
        <li class="list-inline-item"><img decoding="async" data-value="4e664dae1bafe49f19fb4103277a6b93" src="/projects/Pix2Vox/3D-Objects/4e664dae1bafe49f19fb4103277a6b93.png" alt="Rendering"/></li>
        <li class="list-inline-item"><img decoding="async" data-value="c945a7c777676cb014bc7794148ca0b9" src="/projects/Pix2Vox/3D-Objects/c945a7c777676cb014bc7794148ca0b9.png" alt="Rendering"/></li>
        <li class="list-inline-item"><img decoding="async" data-value="346d1a548be65182a67ac8a08d7e171" src="/projects/Pix2Vox/3D-Objects/346d1a548be65182a67ac8a08d7e171.png" alt="Rendering"/></li>
    </ul>
</div> <!-- #renderings -->
<canvas id="c"></canvas>
<script src="https://cdn.jsdelivr.net/npm/three@0.110.0/build/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.110.0/examples/js/controls/OrbitControls.js"></script>
<script>
function loadVoxels(voxels){const canvas=document.querySelector("#c");const renderer=new THREE.WebGLRenderer({canvas});const cellSize=32;const fov=75;const aspect=2;const near=0.1;const far=1000;const camera=new THREE.PerspectiveCamera(fov,aspect,near,far);camera.position.set(-cellSize*.3,cellSize*.8,-cellSize*.3);const controls=new THREE.OrbitControls(camera,canvas);controls.target.set(cellSize/2,cellSize/3,cellSize/2);controls.update();const scene=new THREE.Scene();scene.background=new THREE.Color("white");const ambient=new THREE.AmbientLight(0xffffff,0.5);scene.add(ambient);const keyLight=new THREE.DirectionalLight(new THREE.Color("hsl(30, 100%, 75%)"),1.0);keyLight.position.set(-100,0,100);const fillLight=new THREE.DirectionalLight(new THREE.Color("hsl(240, 100%, 75%)"),0.75);fillLight.position.set(100,0,100);const backLight=new THREE.DirectionalLight(0xffffff,1.0);backLight.position.set(100,0,-100).normalize();scene.add(keyLight,fillLight,backLight);const nvoxels=cellSize*cellSize*cellSize;const cell=new Uint8Array(nvoxels);for(let i=0;i<nvoxels ;++i){cell[i]=parseInt(voxels[i])}const geometry=new THREE.BoxBufferGeometry(1,1,1);const material=new THREE.MeshPhongMaterial({color:"#f15a23"});for(let y=0;y<cellSize;++y){for(let z=0;z<cellSize;++z){for(let x=0;x<cellSize;++x){const offset=y*cellSize*cellSize+z*cellSize+x;const block=cell[offset];if(block){const mesh=new THREE.Mesh(geometry,material);mesh.position.set(x,y,z);scene.add(mesh)}}}}function resizeRendererToDisplaySize(renderer){const canvas=renderer.domElement;const width=canvas.clientWidth;const height=canvas.clientHeight;const needResize=canvas.width!==width||canvas.height!==height;if(needResize){renderer.setSize(width,height,false)}return needResize}let renderRequested=false;function render(){renderRequested=undefined;if(resizeRendererToDisplaySize(renderer)){const canvas=renderer.domElement;camera.aspect=canvas.clientWidth/canvas.clientHeight;camera.updateProjectionMatrix()}controls.update();renderer.render(scene,camera)}render();function requestRenderIfNotRequested(){if(!renderRequested){renderRequested=true;requestAnimationFrame(render)}}controls.addEventListener("change",requestRenderIfNotRequested);window.addEventListener("resize",requestRenderIfNotRequested)}
</script>
<script>
$("#renderings img").on("click", function() {
    $("#renderings .active").removeClass("active")
    $(this).addClass("active")
    let modelId = $(this).attr("data-value"),
        modelUrl = "/projects/Pix2Vox/3D-Objects/" + modelId + ".txt"
    $.get(modelUrl, function(voxels) {
        loadVoxels(voxels)
    })
})
</script>
<script>
$("#renderings img").hover(function() {
    let imgSrc = $(this).attr("src")
    $(this).attr("src", imgSrc.replace(".png", ".gif"))
}, function() {
    var imgSrc = $(this).attr("src")
    $(this).attr("src", imgSrc.replace(".gif", ".png"))
})
</script>
<script>
let width = $("#c").parent().width()
$("#c").css({ "width": width, "height": width * 0.5 })
$("#renderings li:first-child > img").click()
</script>

##### License

This project is open-sourced under MIT license.
