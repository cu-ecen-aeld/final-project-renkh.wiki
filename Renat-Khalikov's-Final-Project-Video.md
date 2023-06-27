## Overview
This page provide's an overview of Renat Khalikov's contribution to the AESD Final Project

## Video Outline
See [link to video>](https://drive.google.com/file/d/19-C-Ah-Y7VvSHZzEyvTBGckELAd3xXiQ/view?usp=sharing)

The video demonstrates:

* Overview of the research done on the AAEON hardware compatibility.
* Walk through of Google Repo and bitbaking the image
* Loading and running the image on the AAEON

## Challenges
My most difficult challenge when implementing this project were:

* **Researching hardware compatibility** - By far the hardest part of the project has been researching the NVIDIA Jetson platform and getting a hold of AAEON SDK files. Although NVIDIA does a good job at providing support, drivers, and SDK's for their development kits, it was difficult to understand what the accompanying DTB, drivers, and software tools I need for prototyping and Yocto image development on the AAEON box. There are a lot of NVIDIA hardware variants all which have slight differences in their modules, kernel device tree, pinmux configurations, BPMP/PMIC/mem controller configurations, etc. Additionally there are a lot of issues with adapting the L4T/Jetpack for use with Yocto Project builds as evidenced by [L4T Integration Issues](https://github.com/OE4T/meta-tegra/wiki/L4T-Integration-Issues) page in meta-tegra community. The most critical part of the project was understanding what those issues are so that I can avoid the  risk of bricking my device.
* **Setting up the Yocto repo** - Setting up the repo to support development of the image was also a challenge. Because this project uses multiple repos with various compatibility requirements, it was challenging to set up a development workflow that is extensible and can be reused across multiple projects. Getting familiar with the layering structure was a big learning curve. And managing the complexity of numerous configuration files, layers, recipes and build configurations was time consuming and required a good understanding of underlying components.

## Lessons Learned
The most important topics I learned from this project were:

* Understanding NVIDIA Jetson's firmware packages, modules, kernel device tree, pinmux configurations, etc.
* Creating a custom Yocto image for "unsupported" hardware