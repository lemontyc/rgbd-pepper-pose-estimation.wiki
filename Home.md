Welcome to the RGBD Pepper Pose Estimation wiki!

Here you'll find everything I used to get this project going.

# Architecture 
> Currently ased on [Frustum Pointnets](https://github.com/lemontyc/frustum-pointnets) - [arXiv](https://arxiv.org/abs/1711.08488). 

The general idea is to use a mature 2D detector to identify peppers. Then, search the areas of the detected 2D objects using a 3D detector. 

However, the project is constantly evolving. There are even new (and better implemented) 3D object detection neural networks! (These architectures are more colosely related to Mask-RCNN)

## Original Repositories
These are the repositories where the project was originally based on:
>_These repositories are forks of the original ones. Just in case they disappear in the near future_
* **2D Detection**: 
    * Currently using: [Mask R-CNN](https://github.com/lemontyc/Mask_RCNN)  -  [arXiv]
    (https://arxiv.org/abs/1703.06870)
    * Although exploring alternatives as even `frustum-pointnets` only require a bounding box. More 2D detectors will make the work results better.
* **3D Detection**:
    * [Frustum Pointnets](https://github.com/lemontyc/frustum-pointnets) - [arXiv](https://arxiv.org/abs/1711.08488) (2017) Tensorflow, implemented on python 2 (Apparently works on python 3)
    * [Frustum Convnet](https://github.com/lemontyc/frustum-convnet) - [arXiv](https://arxiv.org/abs/1903.01864) (2019) PyTorch, implemented in python 3! (Strongly based on F-pointnets)

# Tools
## Labelling Tools
* **2D Annotations**: 
    * [VGG Image Annotator (VIA)](https://www.robots.ox.ac.uk/~vgg/software/via/) 
* **3D Annotiations**: 
    * [Supervise.ly](https://supervise.ly/)
* **2D/3D Labelling ALL in ones solution**:  
    * [Supervise.ly](https://supervise.ly/)