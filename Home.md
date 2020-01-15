# Target Tracking
## 1. Kalman Filtering
I use Kalman filtering to fuse bounding box coordinates from a neural network detection and a KTL tracker. The state variable is the bounding box coordinates _**x**=(x_min, y_min, x_max, y_max)_. I consider the KTL tracker as a motion model.  
_**x**=**Ax** + **e**_  
where _**A**_ is an affine transformation matrix from the KTL tracking features, _**e**_ is an independent Gaussian noise vector. Object detection from a deep neural network is used as an observation model to update the state variable.  
_**z**=**Cx** + **w**_  
where _**C**_ is an identity matrix, and _**w**_ is an independent Gaussian noise vector for the observation model.  

Algorithm:  
(1) Motion  
_**x**(t) = **A**(t) **x**(t-1)_  
_**Cov**(t) = **A**(t) **Cov**(t-1) **A**(t)^T + **R**_  
_**e** ~ N(**0**,**R**)_  

(2) Observation  
_**K** = **Cov**(t) (**Cov**(t) + **Q**)^(-1)_  
_**x**(t) = **x**(t) + **K**[**z**(t)-**x**(t)]_  
_**Cov**(t) = (**I** - **K**)**Cov**(t)_  
_**w** ~ N(**0**, **Q**)_

## 2. Registration
#### (1). Bounding box registration
A new bounding box will be registered if its IoU (intersection over union) with any existing bounding boxes is smaller than a threshold.

#### (2). Pointcloud semantics registration

