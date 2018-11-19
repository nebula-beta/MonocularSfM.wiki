## Next View Selection

根据每张图像（未注册）能够看到3D点数量的多少来进行选择.

但是，这种方法并没有考虑到2D-3D点对应中的2D点在图像上的分布，如果这些2D点聚集在图像中的某个局部，那么可能导致不稳定. 所以，另一个更好的方法就是既考虑2D-3D点对应的数量，又考虑2D点在图像上的分布.

## Register Success Criteria

首先，待注册的图像的2D-3D点对应的数量不能够低于`abs_pose_min_num_inlier`.

接着，对待注册的图像进行PnP位姿求解，此时需要提供参数`abs_pose_ransac_confidence`和`abs_pose_max_error`.

然后，求解得到位姿后，若2D-3D点对应内点的数量大于`abs_pose_min_num_inlier`，那么说明已经注册成功了。

最后，使用该位姿，对该图像的2D点进行三角测量，并用阈值`tri_max_error`和`tri_min_angle`对新得到的3D点过滤.

## Parameter Selection

`abs_pose_min_num_inlier = 30`

`abs_pose_ransac_confidence = 0.999`  # P3P时，若RANSAC太早结束，那么会导致不好的位姿

`abs_pose_max_error = 12.0`

`tri_max_error = 2.0`

`tri_min_angle = 1.5`