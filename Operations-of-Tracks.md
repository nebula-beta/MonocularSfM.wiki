
## Complete
在BA之后，某些不在`Track`中的2D点，或者原来在`Track`中，但是被过滤掉的2D点，又能够重新回到`Track`中去.

将2D点重新添加到某个`Track`中的操作叫做`CompteTrack`.

具体操作就是：
1. 访问Track中的所有2D点， 每个2D点根据SceneGraph找其所有的匹配点.
1. 遍历这些匹配点，找到其中没有3D点的2D点，并且该2D点所在的图像已经注册了.
1. 将当前Track的3D点投影到该2D点所在的图像上，若满足可见性要求，并且重投影误差大于`complete_tri_max_error`，那么则认为该2D点是内点，进行补全，并且进行级联补全（transitive=5).


## Merge



## Filter

## Parameter Selection



