# Matter.Bounds 
>边界

## 方法
` Matter.Bounds.contains(bounds, point)`
> 判断指定的边界里是否里包含指定的点

` Matter.Bounds.create(vertices)`
> 根据坐标创建一个新的边界

` Matter.Bounds.overlaps(boundsA, boundsB)`
> 两个边界的重叠部分

` Matter.Bounds.shift(bounds, position)`
> 改变边界的方向（有待实践）

` Matter.Bounds.translate(bounds, vector)`
> 通过给定的矢量转换边界

` Matter.Bounds.update(bounds, vertices, velocity)`
> 通过给定的坐标系和给定的速度来更新和扩展边界