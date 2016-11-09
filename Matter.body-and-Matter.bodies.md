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

`Matter.Body.setPosition(body, position) `
> 立刻设置物体的位置，其它属性不变

`Matter.Body.setStatic(body, isStatic) `
>设置物体为静止，包括静止标识和设置质量惯性为无限大

`Matter.Body.setVelocity(body, velocity) `
>设置物体的速度，其他属性保持不变

`Matter.Body.setVertices(body, vertices)`
>设置物体的顶点,并且更新物体的各项属性。顶点会自动转换为质量中心点（待）。然后他们会根据body.position自动转换为坐标

>vertices应当符合Matter.Vector矢量 或者Matter.Verticess数组的格式要求。顶点必须是凸面，凹面不支持

`Matter.Body.translate(body, translation)`
>根据给定的矢量并且基于现在的位置移动物体。速度（待）

`Matter.Body.update(body, deltaTime, timeScale, correction)`
> 为指定的物体执行一次模拟帧，包括更新位置和使用Verlet积分法计算角度

##属性 
`body.angle`
>指定物体的弧度

`body.angularSpeed`
>在最后一次body.update后物体的角速度，它只读，且是一个正数。

`body.angularVelocity`
>在最后一次body.update后物体的角速率，它只读。如果你要修改角速率，你应该应用一个力矩或者改变物体的角度

`body.area`
>在Body.create创建的时候测量物体凸面的面积（待）

`body.axes`
>一组独一无二的用来碰撞检测的轴线向量。在Body.creat时会根据凸面自动计算。会被body.update更新。

`body.bounds`
>边界，定义了物体的aabb算法的计算范围。Body.create时会被自动创建并且会被Body.update不断更新

`body.collisionFilter`
>用于指定物体的碰撞过滤器属性

>碰撞遵循以下规则
* 如果两个物体有相同的collisionFilter.group非零值，并且值为正数，它们总会发生碰撞，如果值为复数则永远不会碰撞
* 如果两个物体有着不同的collisionFilter.group值或者其中一个物体的为0，类/标记规则会应用如下
>每个物体都属于一个由collisionFilter.category赋予的碰撞类。这个值用作位域（？？？）并且每个类都有唯一的位域，这意味着这个属性值属于[1，2^31]范围内。所以，共有32个不同的冲突类可用。

>每个物体也定义了一个由collisionFilter.mask赋予的碰撞位标记，指定了将要以什么种类发生碰撞。

>使用类/标记规则，物体a物体b如果各自的碰撞位标记里都包含了其它一方的碰撞类，那他们就会碰撞。比如(categoryA & maskB) !== 0 and (categoryB & maskA) !== 0都会发生碰撞

`body.collisionFilter.category`
>

`body.collisionFilter.group`
>

`body.collisionFilter.mask`
>

``
>






## Matter.bodies
>Body内置的方形、规则多边形等等物体。 

