## Matter.body 
>物体（刚体）
## 方法 Methods
` Matter.Body.applyForce(body, position, force)`
> 从给定的空间里给予物体一个力，包括产生的力矩

`Matter.Body.create(options) `
> 创造一个新的物体模型。options的参数可以重写默认参数的任何值。默认情况下所有的参数都有默认值，其中许多是基于别的参数自动计算的。在顺时针指令里必须指定Vertices顶点（待修改）。看下面的属性章节可以得到options对象的详细信息。

`Matter.Body.nextGroup([isNonColliding=false])`
> 返回下一组将会碰撞的物体的编号。如果isNonColliding=true，则返回相反的结果

`Matter.Body.rotate(body, rotation)`
>基于物体现在的角度，无角速度地旋转物体指定的角度大小。

`Matter.Body.scale(body, scaleX, scaleY, [point])`
>基于给定的点（默认中心点）放大物体，包括更新其物理属性（质量边界轴线等等）

`Matter.Body.set(body, settings, value)`
>使用合适的设置函数（如果函数存在的话）将给定的setting设置到物体上。在性能瓶颈的时候优先使用真实设置函数。（一脸懵逼待修改）

`Matter.Body.setAngle(body, angle)`
>立刻设置物体的角度。角速度、力、方向。速度等等都不会改变

`Matter.Body.setAngularVelocity(body, velocity)`
>立刻设置物体的角速度。其他属性不会变

`Matter.Body.setDensity(body, density)`
>设置物体的密度，质量会跟着发生改变

`Matter.Body.setInertia(body, inertia)`
>设置质量，密度也会跟着变化

`Matter.Body.setParts(body, [body], [autoHull=true])`
>设置物体的零件，并且更新质量、惯性和几何中心。每个零件都有它要附着的物体。默认零件的凸面会自动计算并附着到物体上，除非指定了autoHull=false。注意，这个方法会确保body.parts的第一个零件会一直附着在物体上。










## Matter.bodies
>Body内置的方形、规则多边形等等物体。 

