## 通过IP定位，并获取当地的天气
*** 
在网站中若想获取登陆地点的天气，需要通过两个步骤进行操作    
### 第一步：通过用户IP定位获取登陆地址   
通过百度地图API-->IP定位获取用户的登陆地址，其restAPI是：    
	http://api.map.baidu.com/location/ip //HTTP协议 
	
	https://api.map.baidu.com/location/ip //HTTPS协议

    
请求参数      

| 一个普通标题 | 一个普通标题 | 一个普通标题 |  
| ------ | ------ | ------ |  
| 短文本 | 中等文本 | 稍微长一点的文本 |  
| 稍微长一点的文本 | 短文本 | 中等文本 |    

| 参数名称 | 参数含义 | 类型	备注 |    
| ------ | ------ | ------ |  
| ip | 用户上网的IP地址，请求中如果不出现或为空，会针对发来请求的IP进行定位 | string 可选 |    
|ak|开发者密钥，可在API控制台申请获得|string  必填|    
|sn|若用户所用AK的校验方式为SN校验时该参数必填。其他AK校验方式的可不填写	|string 可选|    
|coor|设置返回位置信息中，经纬度的坐标类型，分别如下：coor不出现、或为空：百度墨卡托坐标，即百度米制坐标coor = bd09ll：百度经纬度坐标，在国测局坐标基础之上二次加密而来coor = gcj02：国测局02坐标，在原始GPS坐标基础上，按照国家测绘行业统一要求，加密后的坐标注意：百度地图的坐标类型为bd09ll，如果结合百度地图使用，请注意坐标选择	|string 可选|    

调用实例：    

	http://api.map.baidu.com/location/ip?ip=xx.xx.xx.xx&ak=您的AK&coor=bd09ll
	或    
	https://api.map.baidu.com/location/ip?ip=xx.xx.xx.xx&ak=您的AK&coor=bd09ll

返回去的json数据    

	{  
	    address: "CN|北京|北京|None|CHINANET|1|None",    #详细地址信息  
	    content:    #结构信息  
	    {  
	        address: "北京市",    #简要地址信息  
	        address_detail:    #结构化地址信息  
	        {  
	            city: "北京市",    #城市  
	            city_code: 131,    #百度城市代码  
	            district: "",    #区县  
	            province: "北京市",    #省份  
	            street: "",    #街道  
	            street_number: ""    #门牌号  
	        },  
	        point:    #当前城市中心点  
	        {  
	            x: "116.39564504",    #当前城市中心点经度
	            y: "39.92998578"    #当前城市中心点纬度
	        }  
	    },  
	    status: 0    #结果状态返回码  
	}
###  第二步：通过国家气象局API获取天气信息    
(太坑了  已经不更新数据了，但接口依然能用  城里套路深)    
此处主要操靠下方两个博客，不再详述
> http://lbsyun.baidu.com/index.php?title=webapi/ip-api    
> https://www.cnblogs.com/wangjingblogs/p/3192953.html?tdsourcetag=s_pctim_aiomsg    
> https://my.oschina.net/cart/blog/189839    
