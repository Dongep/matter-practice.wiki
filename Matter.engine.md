#Matter.engine 
>引擎是管理着更新模拟世界的容器。参见Matter.Runner去选择合适的游戏框架。

##Methods

`Matter.Engine.clear(engine)`
>清除引擎，包括模拟世界，零件，和？？（待）

`Matter.Engine.create([options])`
>创建一个新引擎。options参数是对象，可以指定任何你想重写的默认属性。所有属性都有默认值，许多是基于其他属性来自动计算的。看properties章节获取详细信息。

`Matter.Engine.merge(engineA, engineB)`
>合并两个引擎，保持引擎A的配置，替换掉来自引擎B的模拟世界。

`Matter.Engine.run(engine)`
>Runner.run的别名，通过Matter.Runner获得详细信息。

`Matter.Engine.update(engine, [delta=16.666], [correction=1])`
>大意是更新一帧（待）

##Properties
>以下属性是在Matter.Engine.create创建时经由options传入的

`engine.broadphase`
>broadphase（碰撞检测粗测阶段）控制器的实例。默认值是由 Engine.create 创建的Matter.Grid实例

`engine.constraintIterations`
>在表现每次更新时，一个指定了约束迭代次数的整数。越高的值就会有越高质量的模拟，但同时也消耗更多性能。默认值为2，是比较合适的。

`engine.enableSleeping`
>一个指定了是否通过Matter.Sleeping模块的设置来允许睡眠的标识。睡眠状态可以提高稳定性和性能，但会损失精准度。

`engine.positionIterations`
>在表现每次更新时，一个指定了位置迭代次数的整数。越高的值就会有越高质量的模拟，但同时也消耗更多性能。

`engine.render(已弃用)`
>一个渲染控制器的实例。默认值是又Engine.create创建的Matter.Render实例。可以基于Matter.Render自定义一个渲染器模块然后通过它的一个实例经由options.render传递到Engine.create

>一个自定义的渲染器对象至少包含三个函数：create, clear and world (see Matter.Render) 

`engine.timing`
>一个包含了引擎的时间系统的对象

`engine.timing.timeScale`
>一个指定了全局时间伸缩的数字。

`engine.timing.timestamp`
>代表了当前的模拟时间（从0开始，毫秒级）的数字。每次Engine.update就是加一个delta值

`engine.velocityIterations`
>在表现每次更新时，一个指定了速度迭代次数的整数。越高的值就会有越高质量的模拟，但同时也消耗更多性能。

`engine.world`
>包含了所有物体和约束的世界（复合对象）

##事件
`Events.on(engine, "afterUpdate", callback)`
>在引擎update后或者是碰撞发生后触发

`Events.on(engine, "beforeUpdate", callback)`
>在引擎update之前触发

`Events.on(engine, "collisionActive", callback)`
>在引擎update后触发，提供在这个时刻所有的已经碰撞的物体对列表

`Events.on(engine, "collisionEnd", callback)`
>在引擎update后触发，提供在这个时刻已经结束碰撞的物体对列表

`Events.on(engine, "collisionStart", callback)`
>在引擎update后触发，提供在这个时刻已开始碰撞的物体对列表