## Matter.body 
>物体（刚体）
## 方法 Methods

` Matter.Body.applyForce(body, position, force)`
> 从给定的空间里给予物体一个力，包括产生的力矩

`Matter.Body.create(options) `
> 创造一个新的物体模型。options的参数可以重写默认参数的任何值。默认情况下所有的参数都有默认值，其中许多是基于别的参数自动计算的。在顺时针指令里必须指定Vertices坐标（待修改）。看下面的属性章节可以得到options对象的详细信息。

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
>设置物体的零件，并且更新质量、惯性和几何中心。每个零件都有它要附着的物体。默认零件的凸包会自动计算并附着到物体上，除非指定了autoHull=false。注意，这个方法会确保body.parts的第一个零件会一直附着在物体上。

`Matter.Body.setPosition(body, position) `
> 立刻设置物体的位置，其它属性不变

`Matter.Body.setStatic(body, isStatic) `
>设置物体为静止，包括静止标识和设置质量惯性为无限大

`Matter.Body.setVelocity(body, velocity) `
>设置物体的速度，其他属性保持不变

`Matter.Body.setVertices(body, vertices)`
>设置物体的坐标,并且更新物体的各项属性。坐标会自动转换为质量中心点（待）。然后他们会根据body.position自动转换为坐标

>vertices应当符合Matter.Vector矢量 或者Matter.Verticess数组的格式要求。坐标必须是凸包，凹面不支持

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
>在Body.create创建的时候测量物体凸包的面积（待）

`body.axes`
>一组独一无二的用来碰撞检测的轴线向量。在Body.creat时会根据凸包自动计算。会被body.update更新。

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

`body.density`
>定义了物体的密度。在body.creat时会自动根据物体的密度尺寸来计算质量，

`Body.friction`
>定义物体表面的摩擦力，值在0-1之间

`Body.frictionAir`
>定义空气阻力

`Body.frictionStatic`
>定义静止摩擦力

`Body.id`
>在Body.create时通过 Common.nextId产生的一个独一无二的识别码（数字）

`Body.inertia`
>物体的惯性,会被自动计算。如果修改这个值，必须也修改body.inverseInertia（1 / inertia）（反向惯性）

`Body.inverseInertia`
>反向惯性

`Body.inverseMass`
>质量惯性。修改这个值必须也要修改body.mass 属性

`Body.isSensor`
>用来指示物体是否是一个传感器的标识。传感器会触发碰撞事件,但是不会产生物理性的反应。

`Body.isSleeping`
>用来指示物体是否是睡眠状态的标识。睡眠状态的物体接近固定物体，除了能被唤醒。如果要设置物体为睡眠状态，你应该按要求使用Sleeping.set而不是只设置标识。

`Body.isStatic`
>用来指示物体是否是固定物的标识。使用Body.setStatic而不是只设置这个标识。

`Body.label`
>一个用于帮助用户识别和管理物体的任意字符串

`Body.mass`
>一个定义物体质量的数字,虽然也许更适合指定物体的密度。如果你修改这个值，也一定要修改body.inverseMass (1 / mass) 属性。

`Body.motion`
>衡量物体当前动能的数字（speed和angularSpeed的组合）。只读。

`Body.parent`
>如果物体不属于其他的物体，就是对自己的引用。否则就是对属于的物体的引用。

`Body.parts`
>组成这个物体的物体们的数组。数组里的第一个物体总是代表当前总的物体个体。所有parts零件里的物体共同组成了当前的总物体。零件允许有空隙相互重叠或者是凹的。零件不应该被加进world，他们组成的总物体才应该被加进去。在设置零件的时候使用Body.setParts 来确保所有的属性能被正确更新。

`body.position`
>一个指定了物体的坐标的矢量

`body.render`
>一个定义了Matter.Render模块要渲染的当前body渲染属性的对象。相关属性见英文文档

`body.restitution`
>一个定义了物体回恢复能力（弹性）的数字。值在0-1之间。0意味着没有弹性。注意，碰撞后的反应是基于物体所有的零件，restitution值基于以下公式计算Math.max(bodyA.restitution, bodyB.restitution)

`body.sleepThreshold`
>定义一个速度的最低门槛，低于这个门槛，物体就会被atter.Sleeping模块设置为睡眠状态（如果睡眠状态在引擎里可用）

`body.slop`
>定义了多远时物体才能被允许陷入或者旋转进其它物体。避免改变它，除非你确切地知道slop在引擎中的作用。

`body.speed`
>一个用来衡量在最后一次Body.update后的速率的数字。只读的正数

`body.timeScale`
> 用于允许物体的时间缩放的数字（就是说可以慢动作快动作）

`body.torque`
>指定物体转矩的数字。每次body.update后会置0。

`body.type`
>指定了物体类型

`body.velocity`
>一个用来衡量在最后一次Body.update后的速度的数字。只读。如果要修改它，应该给物体施加力或者改变物体的方向。

`body.vertices`
>指定物体凸包的坐标对象组。比如：[{ x: 0, y: 0 }, { x: 25, y: 50 }, { x: 50, y: 0 }]

>在经由Body.create创建时，这些坐标会自动转换为坐标body.position。（待）

##events
>以下事件会通过<span class="prefix">Matter.</span>Body.create分发到用Matter.Events.on绑定事件的对象。

`Events.on(body, "sleepEnd", callback)`
>在一个物体结束睡眠时触发

`Events.on(body, "sleepStart", callback)`
>在一个物体进入睡眠时触发





## Matter.bodies
>Body内置的方形、规则多边形等等物体。 

