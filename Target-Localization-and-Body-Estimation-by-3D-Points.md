## 3. Camera Model
I follow the camera model and back-projection of points to rays in [Hartley and Zisserman's book](http://cvrs.whu.edu.cn/downloads/ebooks/Multiple%20View%20Geometry%20in%20Computer%20Vision%20(Second%20Edition).pdf). Rather than pseuo-inverse of P, finite camera model is used to pack-project a ray from a point _**x**_ in image frame.  
_**X** = (**C** + u **M**^(-1)**x**, 1)_  
where _**C**_ is the camera center in the global coordinate system, _u_ is a positive scalar, in the case of finite cameras _**M**_ is a non-singular matrix _**M** = **KR**_, _**K**_ is intrinsic camera matrix, _**R**_ is the camera rotation matrix w.r.t. the global coordinate system.

## 4. 3D particles
#### (1). 3D point contained in a cone
A cone is composed of 4 3D rays reprojected from a bounding box using the above camera model. To decide if a point is in the cone, I first represent the cone by 4 half spaces converted from the 4 3D rays:  
__**HX** >= **0**__  
where _**H**_ is a 4x3 matrix composed of 4 rows of normal vectors (of the half spaces), and _**X** = (x, y, z)_ is the 3D point to be decided. If the inequality is satisfied, the point is in the cone; otherwise, not.  
Note: A normal vector of two vectors can be computed from cross product. The normal vector direction, which can be obtained the order of cross product, determines the half-space directions.

#### (2). 3D point transformation
The above formula requires points in camera coordinate system. Thus, I convert points in world coordinate system to points in camera coordinate system as follows:  
_**P**(c) = **T**(w2c) **P**(w)_  
where _**P**(c)_ is points in camera coordinate system, _**P**(w)_ is points in world coordinate system, _**T**(w2c)_ is transform from world to camera, _**T**(w2c)=**T**(c2w)^(-1)_, and _**T**(c2w)=**T**(b2w)**T**(c2b)_.

#### (3). 3D point generation(initialization)
To randomly generate 3D points in a cone, there are the following steps.  
- randomly generate 3D points in a rectangle that is the intersection between the cone and the plane z=1 in the camera coordinate system: _**p**=a1* **ray**1 + a2* **ray**2 + a3* **ray**3 + a4* **ray**4_, where _a1+a2+a3+a4=1_, and _a1,a2,a3,a4>=0_  
- randomly scale the above points: _**p**=a**p**_, where _a_ is a random scalar  
- convert the points to world coordinate system  

In practice, I use matrix form of the above steps to generate a bunch of points. 
```
A ~ U(4, n) # n is the number points
S = Diag(|A|) # |.| is manhattan distance of all columns
A_ = AS^(-1) # all the columns of A_ are random (a1, a2, a3, a4) above
P = C^(T)A_ # C is a cone, C=[r1, r2, r3, r4]
z = aU(n) + b # a uniform sampling of z distances in a certain range
Z = Diag(z)
P_ = PZ
P_c = H(P) # H(.) is homogeneous transform
P_w = TP_c # T is transformation from camera frame to world frame
```
![3D points generation](https://github.com/ZhiangChen/target_mapping/blob/master/img/points_generation.png)

#### (4). Update points
I use importance sampling to update points. More weights are put on the points with smaller _**HX**_, which means points closer to the bounding box cone are more weighted. Then the points are resampled from a Gaussian distribution, and the resample number is proportional to the weights. The steps of updating points are described as follows:  
```
X_ = X + w # w is updating noise
Z = HX_ >=0 # Z is the points in a bounding box
Y = HX_ <0 # Y is the points out of the bounding box
D = min(HZ) # min(.) is to get the minimum of column values, 
# so D is a vector of the minimum distances to any bounding box edges
sigma = a(T - N)/T  # T is the total number of points, 
# N is the number of points in the bounding box,
# a is a proportional gain
W = N(D, sigma) # D is the distance to mean value, W is the weights for all points
Y_ ~ <Z, W> # importance sampling/ resampling Y proportional to W
X_ = Y_ + Z
```
In addition, when a bounding box is too close to the image edge, the updating should be different because the bounding box may only capture a part of an object body.

#### (4)*. Update points
I also update points following the [depth filter](https://github.com/uzh-rpg/rpg_svo) method, which reprojects 3D points to images and resamples them based on their positions with respect to a bounding box. 
```
X_ = T(X + w) # w is updating noise, T is a transform from world to camera
x_ = proj(X_)
p = P(x|bbox) 
X ~ Importance_Sampling(p) # X is updated 3D points
```
_P(**x**|bbox)_ is a two-variable distribution composed of Gaussian and uniform distributions, which is similar to the measurement posteriori in [SVO](http://rpg.ifi.uzh.ch/docs/ICRA14_Forster.pdf). The Gaussian distribution has a mean at the center of the bounding box and deviations as the half length of edges; the uniform distribution covers the bounding box. 

[video]( https://www.youtube.com/watch?v=0n6vP2FJ5vM)

#### (5). Ellipsoid representation
The center of an ellipsoid representation is the mean of 3D points. The three major axes of the ellipsoid representation are acquired from the [Principle Component Analysis](https://en.wikipedia.org/wiki/Principal_component_analysis#Covariances).

#### (6). Measurements
When updating 3D points, the following metrics are also computed:
- [Kullback–Leibler divergence](https://en.wikipedia.org/wiki/Kullback%E2%80%93Leibler_divergence#Multivariate_normal_distributions) (KL divergence): Localization is confirmed when KL divergence is smaller than a threshold. i.e. KL(_P_old_ | _P_new_), the entropy of _P_new_ with respect to _P_old_.
- [Differential entropy](https://en.wikipedia.org/wiki/Multivariate_normal_distribution#Differential_entropy): Either too compact or too sparse 3D points will be considered as false detection.