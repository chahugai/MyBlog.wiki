先看这几句代码

	String s1 = "String";  
	String s2 = "String";  
	System.out.println(s1 == s2 );  
	System.out.println(s1.equals(s2));  
 

结果为：

	true
	
	true

 

这个结果说明什么呢？

**在java中**

-  ==是比较引用的，即在内存中的地址。
-  而String的equals()是比较内容。

 

**第二个true无可争议**，因为s1和s2的内容显然 相同。

 

**第一个true呢？**

这说明s1和s2的地址相同，s1和s2的地址为什么会相同？

查阅资料，发现 ：

	String s1 = "String";

这种方式，java首先会在缓冲区查找是否有"String"这个常量对象，有就直接将其地址赋给s1，没有就创建一个"String"，然后将其赋给s1;然后        

	String s2 = "String";

java同样会在缓冲区中查找"String"，这次能查找到了，因为s1创建了一个"String",所以会将其地址赋给s2，如此，s1和s2便有了相同的地址。