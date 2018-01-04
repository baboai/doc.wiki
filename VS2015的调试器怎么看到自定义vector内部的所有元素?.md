# 问题
VS2015的调试器能看到std::vector内部的所有元素,而我实现的vector只能看到指针,debugger并不知道我这个指针指着的内存里有多少个对象,但VS凭什么知道std::vector里有多少对象? 这怎么实现的? VS在这里用了什么魔法?

![](https://github.com/baboai/doc/blob/master/image/VS2015DebugVisualizer/1.jpg)
![](https://github.com/baboai/doc/blob/master/image/VS2015DebugVisualizer/2.jpg)

PS: 我知道点内存监视是可以看的,但是我就想像std::vector这样看,怎么办?

# 解法
VS在这里用的魔法叫做Debug Visualizer，通过叫natvis的xml文件描述对象的内存布局以及如何显示。如果希望自己的类也能有自定义的显示，只要写一个natvis文件即可。

1. 在工程中添加魔法卷轴。

![](https://github.com/baboai/doc/blob/master/image/VS2015DebugVisualizer/3.jpg)

2. 在卷轴上写好要吟唱的魔法。
```xml
<?xml version="1.0" encoding="utf-8"?> 
<AutoVisualizer xmlns="http://schemas.microsoft.com/vstudio/debugger/natvis/2010">
  <Type Name="TestVector&lt;*&gt;">
    <DisplayString>{{size={num}}}</DisplayString>
    <Expand>
      <Item Name="[size]" ExcludeView="simple">num</Item>
      <ArrayItems>
        <Size>num</Size>
        <ValuePointer>ptr</ValuePointer>
      </ArrayItems>
    </Expand>
  </Type>
</AutoVisualizer>
```

3. 见证魔法的奇迹。

![](https://github.com/baboai/doc/blob/master/image/VS2015DebugVisualizer/4.jpg)

4. 施法中重写卷轴，实时生效哦！

![](https://github.com/baboai/doc/blob/master/image/VS2015DebugVisualizer/5.jpg)

内置的natvis文件在%VSINSTALLDIR%Common7\Packages\Debugger\Visualizers，可以找到关于STL的作为参考。

***
* 参考: [Create custom views of native objects](https://msdn.microsoft.com/en-us/library/jj620914.aspx)
* 参考: [VS2015的调试器能看到std::vector内部的所有元素,而我自己写的则不行,这怎么实现的?](https://www.zhihu.com/question/41286979/answer/90423730)

