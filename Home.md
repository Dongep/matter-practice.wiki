# matter-js的简单翻译及使用
# Matter.engine
引擎。一切始于引擎。无论干什么，首先，新建一个引擎。
# Matter.World
物理引擎的世界（也就是一切的容器），所有的物体最终都要添加到世界里
# Matter.body
Body，可以理解为物体（刚体）。
# Matter.bodies
Body内置的方形、规则多边形等等图形。 
# Matter.Bounds
边界
## Bounds的方法
### Matter.Bounds.contains(bounds, point)
判断指定的边界里是否里包含指定的点
### Matter.Bounds.create(vertices)
根据坐标创建一个新的边界
### Matter.Bounds.overlaps(boundsA, boundsB)
两个边界的重叠部分
### Matter.Bounds.shift(bounds, position)
改变边界的方向（有待实践）
### Matter.Bounds.translate(bounds, vector)
通过给定的矢量转换边界
### Matter.Bounds.update(bounds, vertices, velocity)
通过给定的坐标系和给定的速度来更新和扩展边界
# Matter.Common
Matter.Common模块包含了所有模块的共用方法
## Matter.Common的方法(todo
# Matter.Composite
Matter.Composite 复合材料。一个复合材料物体是物体(body)、约束(constraint)、复合材料(composite)的综合体。使用这个模块的时候应该是修改他们间的约束，而不是修改他们的属性。Matter.World也是一种类型的复合材料
