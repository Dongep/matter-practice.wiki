#开始使用
##下面是一个简单的例子

    // 创建方法简写
    var Engine = Matter.Engine,
        Render = Matter.Render,
        World = Matter.World,
        Bodies = Matter.Bodies;

    // 创建一个引擎
    var engine = Engine.create();

    // 创建一个渲染器
    var render = Render.create({
        element: document.body,
        engine: engine
    });

    // 创建两个长方体和一个边界
    var boxA = Bodies.rectangle(400, 200, 80, 80);
    var boxB = Bodies.rectangle(450, 50, 80, 80);
    var ground = Bodies.rectangle(400, 610, 810, 60, { isStatic: true });

    // 把所有的物体加进引擎的模拟世界
    World.add(engine.world, [boxA, boxB, ground]);

    // 运行引擎
    Engine.run(engine);

    // 运行渲染器
    Render.run(render);
