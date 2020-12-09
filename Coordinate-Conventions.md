## Conventions
#### 1. image coordinate systems
![image_coord.png](https://github.com/ZhiangChen/target_mapping/blob/master/img/coord_sys.png)


#### 2. bounding box coordinate system
![image_coord.png](https://github.com/ZhiangChen/target_mapping/blob/master/img/bbox_coord.png)

Bounding box uses the drawing coordinate system. The following is an example  
`bbox = np.array([[[291,187],[405,187],[291,267],[405,267]]])`  
If we want to crop an image with a bounding box,  
```buildoutcfg
(xmin, ymin, boxw, boxh) = cv2.boundingRect(bbox[0,:,:].astype(int))
roi = img[ymin:ymin+boxh,xmin:xmin+boxw]
```

#### 3. camera coordinate system
![pinhole_camera_model.png](https://github.com/ZhiangChen/target_mapping/blob/master/img/pinhole_camera_model.png) 