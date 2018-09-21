## Uncaught SyntaxError: Unexpected token <
*** 
浏览器控制台出现该错误，点进去之后，会发现`html`文件的头部`<!DOCTYPE html>`出报错的主要原因是 `js` 解析错误，通常表现在一下几点：    
1. `js`文件路径错误
2. `js`文件没有放入到框架中
*** 
总之问题是`js`引起的   需要排查`js`相关的内容