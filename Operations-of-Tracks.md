
## Complete
在BA之后，某些不在`Track`中的2D点，或者原来在`Track`中，但是被过滤掉的2D点，又能够重新回到`Track`中去.

将2D点重新添加到某个`Track`中的操作叫做`CompteTrack`.

具体操作就是：
1. 访问Track中的所有2D点， 每个2D点根据SceneGraph找其所有的匹配点.
1. 遍历这些匹配点，找到其中没有3D点的2D点，并且该2D点所在的图像已经注册了.
1. 将当前Track的3D点投影到该2D点所在的图像上，若满足可见性要求，并且重投影误差大于`complete_reproj_max_error`，那么则认为该2D点是内点，进行补全，并且进行级联补全（transitive=5).


## Merge

由于某些原因（例如re-triangulation），会导致一些匹配点分开成两个或多个不想交的集合，每个集合都形成了一个`Track`，所以要对`Track`进行合并。

如果两个`Track`需要合并，那么通过其中一个`Track`中的某个2D点的匹配点会在另外一个`Track`中，根据这个性质来进行补全.

具体操作就是：
1. 访问Track中的所有2D点， 每个2D点根据SceneGraph找其所有的匹配点.
1. 遍历这些匹配点，找到其中有3D点的2D点，并且该3D点不属于当前`Track`，也即另外一个`Track`.
1. 根据`Track`的长度进行加权，合并两个`Track`.
1. 将合并后的`Track`所在的3D点，投影到2D点所在的图像上，若所有的2D点的重投影误差都小于`merge_reproj_max_error`，那么则认为可以合并。

## Filter
`FilterPoint3DWithSmallTriangulationAngle`，
遍历`Track`中的2D点，对重投影误差大于`filter_reproj_max_error`的2D点进行删除。

`FilterPoint3DWithLargeReprojectionError`，
遍历`Track`中的2D点对，只要有1个2D点对的角度大于`filter_tri_min_angle`，那么就不删除该`Track`.



## Parameter Selection
`complete_reproj_max_error = 4.0`

`merge_reproj_max_error = 4.0`

`filter_reproj_max_error = 4.0`

`filter_tri_min_angle = 1.5`


