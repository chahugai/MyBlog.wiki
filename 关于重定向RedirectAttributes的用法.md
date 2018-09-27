<font color=#FF0000>RedirectAttributes</font>是<font color=red >Spring mvc 3.1</font>版本之出来的一个功能，专门用于重定向之后还能带参数跳转的的工具类，在该类中有2中传递参数的方法    
***  
### 第一种  redirectAttributes.addAttributie("param",value);   
    
这种方法相当于直接把参数重定向的连接当中，用户可以在浏览器的url栏中看到传递的参数，相对来说具有一定的安全隐患  
	redirectAttributes.addAttributie("param1",value1);
	
	redirectAttributes.addAttributie("param2",value2);
	
	return:"redirect：/path/list"; 
以上重定向的方法等同于 `return:"redirect：/path/list？param1=value1&param2=value2 "`

---
### 第二种  redirectAttributes.addFlashAttributie("param",value);     
---
这种方式是在重定向的过程中添加隐藏参数，参数不会再浏览器的url栏中显示出来，但是能且只能在重定向的 “页面” 获取param参数值。其原理就是放到session中，session在跳到页面后马上移除对象。即参数会自动添加到mode中并返回到页面中

	redirectAttributes.addFlashAttributie("param1",value1);
	
	redirectAttributes.addFlashAttributie("param2",value2);
	
	return:"redirect：/path/list.html" 

在以上参数均可在页面使用EL表达式获取到参数值${param}
---
#### controller获得redirectAttributes重定向的值例如：    
	redirectAttributes.addFlashAttributie("param1",value1);
	
	redirectAttributes.addFlashAttributie("param2",value2);
	
	return:"redirect：/path/list/"
	
	@RequestMapping("list")
	public List<Student> list(@RequestPrama(value = "param1")String  param1,
	   @RequestPrama(value = "param2")String  param2,...
	){
	    //TODO
	    //your code
	
	}
通过在controller中的list方法体中可以获取到参数值。

####  但是， 但是 当刷新页面时，addFlashAttributie值会丢失，此时要通过`@ModelAttribute("combineRedeemName") String combineRedeemName`从入参中捕获传值

> https://blog.csdn.net/zhaiax672/article/details/71435604