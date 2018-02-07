### 问题描述：
VS编译带Office功能的代码里，出现以下错误：
C:\Program Files\Common Files\Microsoft Shared\VBA\VBA7.1\VBE6EXT.OLB”: No such file or directory

### 解法：
Word缺少VBA文件。
1. 找到C:\Program Files (X86)\Common Files\microsoft shared\VBA\VBA6 文件夹，里面有个VBE6EXT.OLB 文件，记住一定是“C:\Program Files (X86)”里面，这里面存放的都是32位文件，这样才能提取到VBE6EXT.OLB文件。
2. 把这个VBE6EXT.OLB复制到C:\Program Files\Common Files\microsoft shared\VBA\VBA7.1(有的可能是VBA7)中去，看清楚是“C:\Program Files”!这样做是因为64位Office 2013只能调用这个文件夹里面的VBA。