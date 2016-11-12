## Matter.World
> 一个Matter.World相当于一个复合物体，物体、约束、复合物体的聚合体。Matter.World 有些额外的属性，包括重力边界。在Matter.Composite 模块里修改世界的属性优于直接修改世界的属性。Matter.World也有一些方法（在Matter.Composite里是简写的）。

##Methods
`Matter.Composite.add(composite, object)(继承自Composite)`
>普通的新增函数。增加物体约束或者复合材料到给定的复合材料上。会触发复合材料的beforeAdd afterAdd 。

`Matter.World.addBody(world, body) `
>Composite.addBody的别称

`Matter.World.addComposite(world, composite) → `
>Composite.add的别称

`Matter.World.addConstraint(world, constraint) `
>Composite.addConstraint的别称

`Matter.Composite.allBodies(composite)`
>返回给定复合材料内所有的物体和他们的子孙，递归地。
