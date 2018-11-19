## Initial Pair Selection

构建场景图，根据场景图来选择初始化图像对。


## Initial Model Selection

ORB-SLAM是分别使用两个模型来进行估计，然后那个哪个内点数多，那么就用哪个模型.

COLMAP则是也是用来多个模型，估计出内点数后，然后怎么判断来着？？

COLMAP的比较复杂，还是先使用ORB-SLAM的初始化方式好了.

## Initial Success Criteria
首先，用于初始化的图像对之间的匹配的数量要大于一定的阈值`init_min_num_inlier`.

其次，进行初始化时，需要判断使用何种模型来求解位姿（分解单应矩阵 or 分解本质矩阵); 在使用RANSAC估计矩阵时，需要提供参数`init_ransac_confidence`和`init_epipolar_error`(如果使用了本质矩阵）或`init_correspondence_error`.

接着，获取位姿后，对内点（正确的匹配点）进行三角测量，需要对3D点进行过滤；正确3D点的重投影误差应该小于`init_max_reprojection_error`, 角度应该大于`init_min_triangulation_angle`.

最后，如果剩余3D点的数量大于阈值"init_min_num_inlier",那么则说明初始化成功.

## Parameter Selection
`init_min_num_inlier = 100`

`init_ransac_confidence = 0.99`

`init_epipolar_error = 4.0`

`init_correspondence_error = 4.0`

`init_max_reprojection_error = 2.0`

`init_min_triangulation_angle = 4.0 -> 16.0`
