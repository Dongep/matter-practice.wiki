# Matter.Render
> Matter.Render是一个简单的基于html5 canvas的渲染Matter.Engine里实例的渲染器。它用于开发和调试目的，但是也适合简单的游戏。

##Methods
`Matter.Render.create([options]) `
>创建一个新的渲染器。

`Matter.Render.run(render)`
>在requestAnimationFrame事件里不断地更新渲染器canvas

`Matter.Render.setPixelRatio(render, pixelRatio)`
>为渲染器设置像素比例并且更新canvas。设置为auto可以自动设置为合适的像素比

`Matter.Render.stop(render)`
>对指定的render结束执行Render.run

`Matter.Render.world(render)`
>渲染给定的engine's Matter.World对象。这是所有渲染的入口，应该在每次场景变化的时候调用

##Properties
`render.bounds`
>边界对象指定了了绘图的范围。渲染时会自动适应canvas的尺寸（render.options.width和render.options.height）。必须将render.options.hasBounds设置为true才会渲染边界。

`render.canvas`
>要渲染的canvas。如果没有指定canvas，并且render.element已经指定，将会自动创建一个canvas。

`render.context`
>render.canvas节点的2d渲染上下文（渲染环境）

`render.controller`
>对Matter.Render模块的反向引用

`render.element`
>对将要插入canvas的节点的引用（如果render.canvas没有被指定）

`render.engine`
>被使用的Matter.Engine的实例的引用

`render.options`
>渲染器的配置参数

`render.options.hasBounds`
>在渲染的时候render.bounds应当被使用的标识

`render.options.height`
>render.canvas创建canvas时的高度

`render.options.width`
>render.canvas创建canvas时的宽度

`render.textures`
>精灵如纹理缓存

##Events
`Events.on(render, "afterRender", callback)`
>渲染之后触发

`Events.on(render, "beforeRender", callback)`
>渲染之前触发