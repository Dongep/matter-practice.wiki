# Matter.Constraint
>拘束。用来指定并且维持两个物体间的固定距离（或者物体跟世界的边界的固定距离）。强力的拘束可以用来创建弹跳或者橡皮筋
## 方法 Methods
`  Matter.Constraint.create(options)`
> 创建拘束并且返回Constraint对象

## 属性 options

` Constraint.bodyA`
> 首个要被拘束的body

` Constraint.bodyB`
> 另外一个要被拘束的body

` Constraint.id`
> 在Constraint.create()之后由Common.nextId生成的独一无二的数字id（整数）

` Constraint.label`
> 帮助你识别和管理物体的任意字符串name

` Constraint.length`
> 一个用来指定目标的静止拘束距离的数字。它会在Constraint.create时通过被关联的两个物体的最初位置自动计算


