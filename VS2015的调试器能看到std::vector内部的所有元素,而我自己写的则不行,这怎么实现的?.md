VS2015的调试器能看到std::vector内部的所有元素,而我实现的vector只能看到指针,debugger并不知道我这个指针指着的内存里有多少个对象,但VS凭什么知道std::vector里有多少对象? 这怎么实现的? VS在这里用了什么魔法?

