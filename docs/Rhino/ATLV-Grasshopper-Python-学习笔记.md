---
title: ATLV Grasshopper Python 学习笔记
tags: 
    - Rhino
    - grasshopper
categories: book
authors:
    - Alex
date: 2022-04-30 08:46:30
icon: material/grass
---
Rhino网站上系统完整的对于Grasshopper的介绍比较离散。通过练习实例，边学边理解内容是比较好的方式。

可以先看[Grasshooper Primer Third Edition](https://modelab.gitbooks.io/grasshopper-primer/content/)，一本从0入门的基础教程。

然后找到了以下这个网站。有详细的实例，很好的练习素材。 ->[来源网站](http://atlv.org/education/ghpython/) <-
以下例程，一个一个输入进入ghpython运行，在grasshopper里查看生成结果。图片巨多不一一生成。可在原文访问所有的图片。

[toc]


## 0. GH Python参考、资源
   - [RhinoPython 101 Primer](http://www.rhino3d.com/download/IronPython/5.0/RhinoPython101)
     - 本站也有101关键章节的学习翻译笔记
   - [RhinoPython Reference](http://4.rhino3d.com/5/ironpython/)
     - (在犀牛程序)  工具 > Python脚本 > 编辑
     - (在Rhino Python编辑器) 帮助 > 帮助主题
   - [RhinoCommon 参考](http://4.rhino3d.com/5/rhinocommon/)
  
## 1. GH Python 基础
####  1.1 第1行代码
```py
import rhinoscriptsyntax as rs

text = "hello world"
print text

a = rs.AddPoint(0,0,0)
```
![](https://gitee.com/al666ex/RhinoPython101/raw/master/images/ghp/1.1.png)
能写下第一行代码，说明已经配置好ghpython的环境了。导入需要用的模块，定义一个变量，添加一个点。
  - 在ghpython里，print的输出会在ghpython电池的out端输出，并不会像editypythonscript一样在Rhino主界面命令行输出。
  - 如果不对变量a进行赋值，单纯使用`rs.AddPoint(0,0,0)`,并不会在Rhino主界面产生输出点的预览，bake不会产生任何结果。
  - 通过*File path* - *Read file* - ghpython的code输入端，直接在VSCode编辑程序，比较方便。
<!--more-->
#### 1.2 For循环
```PY
import rhinoscriptsyntax as rs

for i in range(10):
    print(i)
```
- 简单的For循环，产生的效果是在out端生成一序列，Rhino界面并未有任何反应，纯数据处理环节

#### 1.3 List 列表

```py
--8<-- "./docs/assets/py/ATLV/g1.3.py"
```

- 展示列表操作，最后输出10个点的列表至a

#### 1.4 if 条件
```py
--8<-- "./docs/assets/py/ATLV/g1.4.py"
```
- 输出a接入`Polyline`的输入，生成的点连成线

#### 1.5 if 条件（2）
```py
--8<-- "./docs/assets/py/ATLV/g1.5.py"
```
- 主要示范elif的用法，生成结果可自行想象

#### 1.6 math库
```py
--8<-- "./docs/assets/py/ATLV/g1.6.py"
```
- 导数math库可以使用库的定义好的数学函数

#### 1.7 随机数
```py
--8<-- "./docs/assets/py/ATLV/g1.7.py"
```
- 生成的点输入`Delaunay Mesh`产生一个风格面

#### 1.8 2维嵌套for循环
```py
--8<-- "./docs/assets/py/ATLV/g1.8.py"
```
- 嵌套两个循环以形成XY矩阵

#### 1.9 循环里的and/or条件
```py
--8<-- "./docs/assets/py/ATLV/g1.9.py"
```
- 考虑多种条件的应用，生成奇怪地形。

#### 1.10  条件和范式
```PY
--8<-- "./docs/assets/py/ATLV/g1.10.py"
```
- 生成了奇怪的图形，这些有什么意义呢，嗯不知道。反正很奇特。

## 2. GH Python:输入

#### 2.1 整型/浮点型输入
```PY
--8<-- "./docs/assets/py/ATLV/g2.1.py"
```
- 需要按原示例，右键设置x,y的Type hint -> int,否则程序会报错。
- VSCode里会显示变量未定义，忽略。放大电池点`+`号添加两个输入，确认变量名与程序里使用的一致。

#### 2.2 点输入
```PY
--8<-- "./docs/assets/py/ATLV/g2.2.py"
```
![](https://gitee.com/al666ex/RhinoPython101/raw/master/images/ghp/2.2.png)
- 查看结果的GH文件里有显示最终结果而附加的电池
- 使用Populate 2D电池生成1000个随机点

#### 2.3 点输入（2）
```PY
--8<-- "./docs/assets/py/ATLV/g2.3.py"
```
- if条件筛选出Y值在整10+2范围的点赋予一个固定大小矩形
- else根据点与attractor的距离成反比赋予不同半径的圆

#### 2.4 点输入（3）
```PY
--8<-- "./docs/assets/py/ATLV/g2.4.py"
```
- 每个点生成一个closePts列表，包含存在阀值内其他点的点。
- 对于closePts内每个元素，如果在阀值内点数量大于等于3，提升此点Z轴并连线到每个阀值内的点
- 很好

#### 2.5 曲线输入：最近均分间的直线
```PY
--8<-- "./docs/assets/py/ATLV/g2.5.py"
```
- 咱也看不出这有啥实际的意义，可能还是学得太少

#### 2.6 曲线输入（2）交叉点
```PY
--8<-- "./docs/assets/py/ATLV/g2.6.py"
```
- 使用了Rhino.Geometry，对于Rhinocommon在官方网站的示例，都是VB和C#的，在这里要理解这个需要抽象能力，感觉python的Rhinocommon接口比C#的更抽象，抽象是个好东西。

#### 2.7 曲面输入:镶板
```PY
--8<-- "./docs/assets/py/ATLV/g2.7.py"
```
- 以u、v数量切分曲面，然后生成平面，相当于把曲面平面近似化，很有意思
- 注意输出是一个曲面

#### 2.8 曲面输入:镶板（2）
```PY
--8<-- "./docs/assets/py/ATLV/g2.8.py"
```
- 以不同的方式同样生成平面，有趣

#### 2.9 曲面输入:镶板（3）
```PY
--8<-- "./docs/assets/py/ATLV/g2.9.py"
```
- 通过放样生成平面
- 注意rg的使用方法，想象一下直接在Rhino里对应的操作是什么，熟悉Rhino API 在ghpython里的调用方法

#### 2.10 曲面输入:镶板（4）
```PY
--8<-- "./docs/assets/py/ATLV/g2.10.py"
```
- 继续镶板，开始有点理解这些花样镶板的作用了，好像是给建筑做表皮用的。

#### 2.11 曲面输入:镶板（5）
```PY
--8<-- "./docs/assets/py/ATLV/g2.11.py"
```
- 继续生成各种镶板

#### 2.12 曲面输入:镶板（6）
```PY
--8<-- "./docs/assets/py/ATLV/g2.12.py"
```
- 加入随机元素继续镶板

#### 2.13 树形数据输入：迭代所有元素
```PY
--8<-- "./docs/assets/py/ATLV/g2.13.py"
```
![看一下树的结构](https://gitee.com/al666ex/RhinoPython101/raw/master/images/ghp/2.13.png)
- 对于树形数据的理解，应该是嵌套列表

#### 2.14 树形数据输入（2）：条件迭代
```PY
--8<-- "./docs/assets/py/ATLV/g2.14.py"
```
- 根据条件对树形数据内部进行迭代处理

#### 2.15 树形数据输入（3）：连接最近的树元素
```PY
--8<-- "./docs/assets/py/ATLV/g2.15.py"
```
- 树形数据数据处理

## 3. GH Python: 函数和递归

#### 3.1 简单函数：1个参数
```PY
--8<-- "./docs/assets/py/ATLV/g3.1.py"
```
- 定义一个函数，并在程序内调用。和正常的用法并无二致。

#### 3.2 简单函数：3个参数
```PY
--8<-- "./docs/assets/py/ATLV/g3.2.py"
```
- 记得输出的曲面要选择Reparameterize,要不然大概率生成的管子会挤到一堆

#### 3.3 线分支函数
```PY
--8<-- "./docs/assets/py/ATLV/g3.3.py"
```
- 尝试理解 

#### 3.4a 直线递归
```PY
--8<-- "./docs/assets/py/ATLV/g3.4a.py"
```
- 调用自身的函数叫递归函数，注意递归的终止条件
- 可以把9输入为一个变量，在grasshopper里从0拉到9，可以看到递归的过程
  
#### 3.4b 直线递归
```PY
--8<-- "./docs/assets/py/ATLV/g3.4b.py"
```
- 同上，另一种递归尝试

#### 3.4c 直线递归
```PY
--8<-- "./docs/assets/py/ATLV/g3.4c.py"
```
- 继续递归，这次是在3维方向上的扩展

#### 3.4d 直线递归
```PY
--8<-- "./docs/assets/py/ATLV/g3.4d.py"
```
- 继续递归，这次会新生成面，直线取5点，用点来生成线、面。

#### 3.5a 通过递归分支直线
```PY
--8<-- "./docs/assets/py/ATLV/g3.5a.py"
```
- 生成树形结构，注意两个矢量的旋转与绽放

#### 3.5b 通过递归分支直线
```PY
--8<-- "./docs/assets/py/ATLV/g3.5b.py"
```
- 请递归理解 

#### 3.6  矩形平面递归
```PY
--8<-- "./docs/assets/py/ATLV/g3.6.py"
```
- ......

#### 3.7 通过递归分支直线->生成方块
```PY
--8<-- "./docs/assets/py/ATLV/g3.7.py"
```
- 通过一条直线的起点pt1和终点pt2，生成向量dir0(Vector3d)
- 两次旋转dir0得到dir1/dir2
- 通过这3个向量，移动pt2得到总共5个点[pt1, pt2, pt2+dir1, pt2+dir2, pt2+axis*dir1.Length/2]，生成包含这5个点的最小box
- 调用自身递归

#### 3.8 曲面上的细分方块
```PY
--8<-- "./docs/assets/py/ATLV/g3.8.py"
```
- 处理盒子的8个端点

#### 3.9 通过递归进行六边形分支
```PY
--8<-- "./docs/assets/py/ATLV/g3.9.py"
```
- ...

#### 3.10 通过递归进行网络细分
```PY
--8<-- "./docs/assets/py/ATLV/g3.10.py"
```
- ......

## 4. GH Python:烘培和物体属性

#### 4.1 烘培着色点
```PY
--8<-- "./docs/assets/py/ATLV/g4.1.py"
```
- 注意调用sc\rd\sd的用法，很繁复

#### 4.2 烘培着色曲线
```PY
--8<-- "./docs/assets/py/ATLV/g4.2.py"
```
- 一样的用法，点换成了曲线

#### 4.3 烘培简单材质的曲面
```PY
--8<-- "./docs/assets/py/ATLV/g4.3.py"
```


## 5. GH Python:面向对象编程

#### 5.1 定义带构造函数的类
```PY
--8<-- "./docs/assets/py/ATLV/g5.1.py"
```
- dd

#### 5.2 添加一个方法
```py
--8<-- "./docs/assets/py/ATLV/g5.2.py"
```
- rs.Addcircle()方法有时会会直接生成目标物体(不知道如何复现这个BUG)，可以改成rg.Circle()也行
- 感谢作者。

#### 5.3 添加一个有返回值的方法
```py
--8<-- "./docs/assets/py/ATLV/g5.3.py"
```
- 类方法返回一个值，直接添加到a输出列表

#### 5.4 添加更多方法
```py
--8<-- "./docs/assets/py/ATLV/g5.4.py"
```
- 一样，可以改用rg方法来实现以避免直接在文件里添加物体
- 如何用rg需要用两个和半径同长度的向量来移动圆心作为矩形的两个角

#### 5.5  作为几何模块的类
```PY
--8<-- "./docs/assets/py/ATLV/g5.5.py"
```
- 类是什么东西，类是一个对象

#### 5.6  作为几何模块的类(2)
```PY
--8<-- "./docs/assets/py/ATLV/g5.6.py"
```
- 类的运用

#### 5.7  作为几何模块的类(3)
```PY
--8<-- "./docs/assets/py/ATLV/g5.7.py"
```
- 生成各种几何体实验

#### 5.8  作为几何模块的类(4)
```PY
--8<-- "./docs/assets/py/ATLV/g5.8.py"
```
- 生成更复杂的形体

## 6. GH Python:可连接的模块

#### 6.1 可连接的模块 1:距离关系的连接
```PY
--8<-- "./docs/assets/py/ATLV/g6.1.py"
```
- 嗯，连接，新玩意，有啥用呢，先看看

#### 6.2 可连接的模块 2:最大连接数与排序
```PY
--8<-- "./docs/assets/py/ATLV/g6.2.py"
```
- 对连接进行一些排序比较处理

#### 6.3 可连接的模块 2:树形输出 
```PY
--8<-- "./docs/assets/py/ATLV/g6.3.py"
```


#### 6.4 可连接的模块 4:3点输出 
```PY
--8<-- "./docs/assets/py/ATLV/g6.4.py"
```
- 感觉有点难度了，快到放弃的时候了
- 接下来把程序贴完，然后继续从头开始学习

#### 6.5 Connective Module 5 : Face Points Output
```PY
--8<-- "./docs/assets/py/ATLV/g6.5.py"
```
- TBD

#### 6.6 Connective Module 6 : Point Output for Specific Geometry Component
```PY
--8<-- "./docs/assets/py/ATLV/g6.6.py"
```
- TBD

#### 6.7. Connective Module 7 : Different Module Types and Links
```PY
--8<-- "./docs/assets/py/ATLV/g6.7.py"
```
- TBD



## 7. GH Python:自定义细分 

#### 7.1  顶点控制 1：偏移顶点
```PY
--8<-- "./docs/assets/py/ATLV/g7.1.py"
```
- 对一张Mesh网格进行随机波动

#### 7.2 Vertex Control 2: Randomize Vertices
```PY
--8<-- "./docs/assets/py/ATLV/g7.2.py"
```
- TBD

#### 7.3 Vertex Control 3: Move Vertices by Attractors
```PY
--8<-- "./docs/assets/py/ATLV/g7.3.py"
```
- TBD

#### 7.4 Subdivision 1: Triangle Center Subdivision 
```PY
--8<-- "./docs/assets/py/ATLV/g7.4.py"
```
- TBD

#### 7.5 Subdivision 2: Triangle Subdivision with Vector Interpolation
```PY
--8<-- "./docs/assets/py/ATLV/g7.5.py"
```
- TBD

#### 7.6 Subdivision 3: Quad Center Subdivision
```PY
--8<-- "./docs/assets/py/ATLV/g7.6.py"
```
- TBD

#### 7.7 Subdivision 4: Quad Subdivision with Vector Interpolation
```PY
--8<-- "./docs/assets/py/ATLV/g7.7.py"
```
- TBD

#### 7.8  Subdivision 5: 1D Fractal Quad Subdivision
```PY
--8<-- "./docs/assets/py/ATLV/g7.8.py"
```
- TBD

#### 7.9 Subdivision 6: Triangular Probabilistic Subdivision
```PY
--8<-- "./docs/assets/py/ATLV/g7.9.py"
```
- TBD

#### 7.10 Subdivision 7: Frame Subdivision
```PY
--8<-- "./docs/assets/py/ATLV/g7.10.py"
```
- TBD

7.11 Subdivision 8: Frame Probabilistic Subdivision
```PY
--8<-- "./docs/assets/py/ATLV/g7.11.py"
```
- TBD

#### 7.12 Subdivision 9: Quad Subdivision
```PY
--8<-- "./docs/assets/py/ATLV/g7.12.py"
```
- TBD

7.13 Subdivision 10: Triangular Subdivision
```PY
--8<-- "./docs/assets/py/ATLV/g7.13.py"
```
- TBD

7.14 Subdivision 11: Quad Subdivision with Randomness
```PY
--8<-- "./docs/assets/py/ATLV/g7.14.py"
```
- TBD

7.15 Subdivision 12: Quad Subdivision with Attractors 
```PY
--8<-- "./docs/assets/py/ATLV/g7.15.py"
```
- TBD

7.16 Subdivision 13: Quad Subdivision with Depth Control by Bitmap
```PY
--8<-- "./docs/assets/py/ATLV/g7.16.py"
```
- TBD

7.17 Subdivision 14: Frame Subdivision with Recursion Control by Bitmap
```PY
--8<-- "./docs/assets/py/ATLV/g7.17.py"
```
- TBD

#### 7.18 Subdivision 15: Quad Probabilistic Subdivision with Depth Control by Area 
```PY
--8<-- "./docs/assets/py/ATLV/g7.18.py"
```
- TBD

7.19 Subdivision 16: Linear Subdivision
```PY
--8<-- "./docs/assets/py/ATLV/g7.19.py"
```
- TBD

7.20 Subdivision 17: Tubular Subdivision
```PY
--8<-- "./docs/assets/py/ATLV/g7.20.py"
```
- TBD

#### 7.21 Subdivision 18: Tubular Subdivision with Tab Faces
```PY
--8<-- "./docs/assets/py/ATLV/g7.21.py"
```
- TBD

#### 7.22 Subdivision 19: Long Edge Subdivision
```PY
--8<-- "./docs/assets/py/ATLV/g7.22.py"
```
- TBD

7.23 Subdivision 20: Mesh Face Offset with Attractors 
```PY
--8<-- "./docs/assets/py/ATLV/g7.23.py"
```

7.24 Subdivision 21: Mesh Face Offset with Randomness
```PY
--8<-- "./docs/assets/py/ATLV/g7.24.py"
```
- TBD

7.25 Subdivision 22: Extruded Face Offset with Attractors
```PY
--8<-- "./docs/assets/py/ATLV/g7.25.py"
```
- TBD

7.26 Subdivision 23: Polyhedron Face Offset with Randomness
```PY
--8<-- "./docs/assets/py/ATLV/g7.26.py"
```

-TBD

#### 7.27 Subdivision 24: Vertex-Based Subdivision 1
```PY
--8<-- "./docs/assets/py/ATLV/g7.27.py"
```

-TBD

#### 7.28 Subdivision 25: Vertex-Based Subdivision 2
```PY
--8<-- "./docs/assets/py/ATLV/g7.28.py"
```

#### 7.29 Subdivision 26: Vertex-Based Polyhedron Subdivision
```PY
--8<-- "./docs/assets/py/ATLV/g7.29.py"
```

#### 7.30 Custom Mesh Tool 1: Dispatch Faces Randomly 
```PY
--8<-- "./docs/assets/py/ATLV/g7.30.py"
```

#### 7.31 Custom Mesh Tool 2: Dispatch Faces by Attractors
```PY
--8<-- "./docs/assets/py/ATLV/g7.31.py"
```

#### 7.32/33/34  Custom Subdivision Combination Example 1
```PY
--8<-- "./docs/assets/py/ATLV/g7.32.py"
```