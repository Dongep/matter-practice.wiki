# Matter.Vectices
>一组顶点是一个由Vertices.create插入了额外索引属性的Matter.Vector 数组。一个Matter.Body 包含了一组代表对象形状（凸面）的顶点。

##Methods

`Matter.Vertices.area(vertices, signed)`
>返回这组顶点组代表的区域

`Matter.Vertices.area(vertices, signed)`
>返回这组顶点的中心点（质心）

`Matter.Vertices.chamfer(vertices, radius, quality, qualityMin, qualityMax)`
>通过平滑这组顶点的角来使其圆滑，并返回一组新的顶点组。radius 参数用来指定每个角的圆滑半径的单个数字或者一个数组。

`Matter.Vertices.clockwiseSort(vertices) `
>按照顶点组对应地点的顺时针顺序排列这组顶点

`Matter.Vertices.contains(vertices, point) `
>如果给定的点在这组顶点的内部则返回true

`Matter.Vertices.create(points, body) `
>创建一组与Matter.Body相对应的顶点组。points参数接受一组已(0, 0)为基点的向量。比如[{ x: 0, y: 0 }, { x: 25, y: 50 }, { x: 50, y: 0 }]。

>Vertices.create 返回顶点组的新数组，很接近于Matter.Vector 对象，但是额外有些必需的高效率冲突检测算法的引用。（待）

>顶点组必需指定顺时针方向

>注意body参数不是可选的，必需提供Matter.Body 的引用

`Matter.Vertices.fromPath(path, body)`
>转换字符串（被空格或者逗号间隔的有序的xy对）为Matter.Body的顶点组。如果转换svg路径，请查看Svg.pathToVertices

`Matter.Vertices.hull(vertices) `
>以一组点的形式返回顶点组的凸面。（待）

`Matter.Vertices.inertia(vertices, mass)`
>返回给定的顶点组在给定的质量下的惯性

`Matter.Vertices.isConvex(vertices) `
>如果顶点组的形状是凸的就返回true（顶点组必须是顺时针方向）

`Matter.Vertices.mean(vertices) `
>返回这组顶点组的平均值

`Matter.Vertices.rotate(vertices, angle, point) `
>原地旋转这组顶点组

`Matter.Vertices.scale(vertices, scaleX, scaleY, point)`
>以point为基点（默认是中心点）就地旋转顶点组

`Matter.Vertices.translate(vertices, vector, scalar)`
>就地移动顶点组


