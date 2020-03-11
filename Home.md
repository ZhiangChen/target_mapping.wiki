# Target Tracking
## 1. Kalman Filtering
I use Kalman filtering to fuse bounding box coordinates from a neural network detection and a KLT tracker. The state variable is the bounding box _**x**=(x_min, y_min, 1, x_max, y_max, 1)_ in homogeneous coordinate system, or _**u**=(x_min, y_min, x_max, y_max)_ in Euclidean coordinate system. I consider the KLT tracker as a motion model.  
_**x**=**Ax** + **e**_  
where _**A** = [[**P**, **0**], [**0**, **P**]]_, _**P**_ is an affine transformation from the KLT tracking features, _**e**_ is a Gaussian noise vector. Object detection from a deep neural network is used as an observation model to update the state variable.  
_**z**=**Cx** + **w**_  
where _**C**_ is an identity matrix, and _**w**_ is a Gaussian noise vector for the observation model.  

Algorithm:  
(1) Motion  
_**x**(t) = **A**(t) **x**(t-1)_  
_**COv**(t) = **A**(t) **COv**(t-1) **A**(t)^T + **R**_  
_**e** ~ N(**0**,**R**)_  

(2) Observation  
_**K** = **Cov**(t) (**Cov**(t) + **Q**)^(-1)_  
_**u**(t) = **u**(t) + **K**[**z**(t)-**u**(t)]_  
_**Cov**(t) = (**I** - **K**)**Cov**(t)_  
_**w** ~ N(**0**, **Q**)_  

In the motion model, I use homogeneous coordinate system because _**A**_ is an affine transformation in 2D homogeneous coordinate system. The Euclidean coordinate system and homogeneous system can be converted by a linear operation:  
_**T_4x6** = [ [1, 0, 0, 0, 0, 0], [0, 1, 0, 0, 0, 0], [0, 0, 0, 1, 0, 0], [0, 0, 0, 0, 1, 0] ]_  
_**u** = **Tx**_  
_**Cov** = **T COv**_  
Euclidean coordinate system rather than homogeneous coordinate system is used in the observation model because the covariance matrix in homogeneous coordinate system is degenerate. In order to update Kalman gain _**K**_, the covariance needs to be invertible. 

## 2. Registration
#### (1). Bounding box registration
A new bounding box will be registered if its IoU (intersection over union) with any existing bounding boxes is smaller than a threshold. A bounding box will be deregistered when the H matrix (in KLT tracker) becomes singular, which implies the target in the bounding box is moving out of the current frame.  
False-positive detection is alleviated by measuring the [differential entropy](https://en.wikipedia.org/wiki/Multivariate_normal_distribution#Differential_entropy) of the bounding box distribution.

#### (2). Pointcloud semantics registration

## 3. Camera Model
I follow the camera model and back-projection of points to rays in [Hartley and Zisserman's book](http://cvrs.whu.edu.cn/downloads/ebooks/Multiple%20View%20Geometry%20in%20Computer%20Vision%20(Second%20Edition).pdf). Rather than pseuo-inverse of P, finite camera model is used to pack-project a ray from a point _**x**_ in image frame.  
_**X** = (**C** + u **M**^(-1)**x**, 1)_  
where _**C**_ is the camera center in the global coordinate system, _u_ is a positive scalar, in the case of finite cameras _**M**_ is a non-singular matrix _**M** = **KR**_, _**K**_ is intrinsic camera matrix, _**R**_ is the camera rotation matrix w.r.t. the global coordinate system.

## 4. 3D particles
#### (1) 3D point contained in a cone
A cone is composed of 4 3D rays reprojected from a bounding box using the above camera model. To decide if a point is in the cone, I first represent the cone by 4 half spaces converted from the 4 3D rays:  
__**HX** >= **0**__  
where _**H**_ is a 4x3 matrix composed of 4 rows of normal vectors (of the half spaces), and _**X** = (x, y, z)_ is the 3D point to be decided. If the inequality is satisfied, the point is in the cone; otherwise, not.  
Note: A normal vector of two vectors can be computed from cross product. The normal vector direction, which can be obtained the order of cross product, determines the half-space directions.

#### (2) 3D point transformation
The above formula requires points in camera coordinate system. Thus, I convert points in world coordinate system to points in camera coordinate system as follows:  
_**P**(c) = **T**(w2c) **P**(w)_  
where _**P**(c)_ is points in camera coordinate system, _**P**(w)_ is points in world coordinate system, _**T**(w2c)_ is transform from world to camera, _**T**(w2c)=**T**(c2w)^(-1)_, and _**T**(c2w)=**T**(b2w)**T**(c2b)_.