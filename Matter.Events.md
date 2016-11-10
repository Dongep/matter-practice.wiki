# Matter.Events
> Matter.Events模块包含了一些触发和监听事件的方法。

##Methods
`Matter.Events.off(object, eventNames, callback)`
>移除事件，如果没有事件名，就移除所有事件

`Matter.Events.on(object, eventNames, callback)`
>绑定事件

`Matter.Events.trigger(object, eventNames, event)`
>触发事件