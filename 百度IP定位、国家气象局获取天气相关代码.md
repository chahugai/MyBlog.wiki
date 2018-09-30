#### 1. 发送API请求    
	 	public static String sendGet(URL url) {
	        String result = StringUtils.EMPTY;
	        BufferedReader in = null;
	        try {
	            String urlNameString = url + "?" + param;
	            URL realUrl = new URL(urlNameString);
	            // 打开和URL之间的连接
	            URLConnection connection = realUrl.openConnection();
	            // 设置通用的请求属性
	            connection.setRequestProperty("accept", "*/*");
	            connection.setRequestProperty("connection", "Keep-Alive");
	            connection.setRequestProperty("user-agent",
	                    "Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1;SV1)");
	            // 建立实际的连接
	            connection.connect();
	            // 获取所有响应头字段
	            Map<String, List<String>> map = connection.getHeaderFields();
	            // 遍历所有的响应头字段
	            for (String key : map.keySet()) {
	                System.out.println(key + "--->" + map.get(key));
	            }
	            // 定义 BufferedReader输入流来读取URL的响应
	             in = new BufferedReader(new InputStreamReader(
                    connection.getInputStream(),StandardCharsets.UTF_8));
	            String line;
	            while ((line = in.readLine()) != null) {
	                result += line;
	            }
	        } catch (Exception e) {
	            System.out.println("发送GET请求出现异常！" + e);
	            e.printStackTrace();
	        }
	        // 使用finally块来关闭输入流
	        finally {
	            try {
	                if (in != null) {
	                    in.close();
	                }
	            } catch (Exception e2) {
	                e2.printStackTrace();
	            }
	        }
	        return result;
	    }
#### 2.读取XML文件 获取城市代码
		/**
	     * 根据城市名称获取城市代码
	     *
	     * @param name
	     * @return
	     */
	    @Override
	    public String getCityCode(String name) {
	        List<WeatherCityCode> weatherCityCodeList = getWeatherCityCodeInstance();
	        String code = null;
	        if (weatherCityCodeList != null) {
	            for (WeatherCityCode cityCode : weatherCityCodeList) {
	                if (name.contains(cityCode.getName()) || cityCode.getName().contains(name)) {
	                    return cityCode.getWeatherCode();
	                }
	            }
	        }
	        return code;
	    }
	
	    /**
	     * 获取城市编号列表
	     *
	     * @return
	     */
	    private List<WeatherCityCode> getWeatherCityCodeInstance() {
	        // 判断是否已创建
	        if (null == cityCodeList||cityCodeList.size()==0){
	            // 多线程等待
	            synchronized (WeatherServiceImpl.class) {
	                // 判断是否已创建    多个新城可能同时
	                if (null == cityCodeList||cityCodeList.size()==0)
	                    cityCodeList = readXMLFile();
	            }
	        }
	        return cityCodeList;
	    }
	
	    /**
	     * 读取xml文件  获取城市名字、城市代码
	     *
	     * @return
	     */
	    private List<WeatherCityCode> readXMLFile() {
	        WeatherCityCode weatherCityCodebean;
	        List<WeatherCityCode> weatherCityCodeList = new ArrayList<>();
	        try {
	            SAXReader reader = new SAXReader();
	            String path =  this.getClass().getResource("/WeatherCode.xml").getPath(); //contextPath + "/src/main/resources/WeatherCode.xml";
	            File file = new File(path);
	            Document document = reader.read(file);
	            Element root = document.getRootElement();
	            List<Element> childElements = root.elements();
	            // 遍历省province
	            for (Element child : childElements) {
	                //遍历城市city
	                List<Element> provinceElements = child.elements();
	                for (Element attr : provinceElements) {
	                    //遍历县城county
	                    List<Element> elementList = attr.elements();
	                    for (Element ele : elementList) {
	                        weatherCityCodebean = new WeatherCityCode();
	                        weatherCityCodebean.setId(ele.attributeValue("id"));
	                        weatherCityCodebean.setName(ele.attributeValue("name"));
	                        weatherCityCodebean.setWeatherCode(ele.attributeValue("weatherCode"));
	                        weatherCityCodeList.add(weatherCityCodebean);
	                    }
	                }
	            }
	        } catch (Exception e) {
	            WebLogUtils.error("未知异常");
	            weatherCityCodeList = Collections.EMPTY_LIST;
	        }
	
	        return weatherCityCodeList;
	    }
#### 3. 城市代码的Bean类
	public class WeatherCityCode {
	
	    /**
	     * -id : 050101
	     * -name : 哈尔滨
	     * -weatherCode : 101050101
	     */
	
	
	    private String id;
	
	    private String name;
	
	    private String weatherCode;
	
	    public String getId() {
	        return id;
	    }
	
	    public void setId(String id) {
	        this.id = id;
	    }
	
	    public String getName() {
	        return name;
	    }
	
	    public void setName(String name) {
	        this.name = name;
	    }
	
	    public String getWeatherCode() {
	        return weatherCode;
	    }
	
	    public void setWeatherCode(String weatherCode) {
	        this.weatherCode = weatherCode;
	    }
	}
#### 4. 百度IP定位的Bean类    
	public class BaiduMapAddress {
	
	    /**
	     * address : CN|北京|北京|None|CHINANET|1|None
	     * content : {"address":"北京市","address_detail":{"city":"北京市","city_code":131,"district":"","province":"北京市","street":"","street_number":""},"point":{"x":"116.39564504","y":"39.92998578"}}
	     * status : 0
	     */
	
	    private String address;
	    private ContentBean content;
	    private int status;
	
	    public String getAddress() {
	        return address;
	    }
	
	    public void setAddress(String address) {
	        this.address = address;
	    }
	
	    public ContentBean getContent() {
	        return content;
	    }
	
	    public void setContent(ContentBean content) {
	        this.content = content;
	    }
	
	    public int getStatus() {
	        return status;
	    }
	
	    public void setStatus(int status) {
	        this.status = status;
	    }
	
	    public static class ContentBean {
	        /**
	         * address : 北京市
	         * address_detail : {"city":"北京市","city_code":131,"district":"","province":"北京市","street":"","street_number":""}
	         * point : {"x":"116.39564504","y":"39.92998578"}
	         */
	
	        private String address;
	        private AddressDetailBean address_detail;
	        private PointBean point;
	
	        public String getAddress() {
	            return address;
	        }
	
	        public void setAddress(String address) {
	            this.address = address;
	        }
	
	        public AddressDetailBean getAddress_detail() {
	            return address_detail;
	        }
	
	        public void setAddress_detail(AddressDetailBean address_detail) {
	            this.address_detail = address_detail;
	        }
	
	        public PointBean getPoint() {
	            return point;
	        }
	
	        public void setPoint(PointBean point) {
	            this.point = point;
	        }
	
	        public static class AddressDetailBean {
	            /**
	             * city : 北京市
	             * city_code : 131
	             * district :
	             * province : 北京市
	             * street :
	             * street_number :
	             */
	
	            private String city;
	            private int city_code;
	            private String district;
	            private String province;
	            private String street;
	            private String street_number;
	
	            public String getCity() {
	                return city;
	            }
	
	            public void setCity(String city) {
	                this.city = city;
	            }
	
	            public int getCity_code() {
	                return city_code;
	            }
	
	            public void setCity_code(int city_code) {
	                this.city_code = city_code;
	            }
	
	            public String getDistrict() {
	                return district;
	            }
	
	            public void setDistrict(String district) {
	                this.district = district;
	            }
	
	            public String getProvince() {
	                return province;
	            }
	
	            public void setProvince(String province) {
	                this.province = province;
	            }
	
	            public String getStreet() {
	                return street;
	            }
	
	            public void setStreet(String street) {
	                this.street = street;
	            }
	
	            public String getStreet_number() {
	                return street_number;
	            }
	
	            public void setStreet_number(String street_number) {
	                this.street_number = street_number;
	            }
	        }
	
	        public static class PointBean {
	            /**
	             * x : 116.39564504
	             * y : 39.92998578
	             */
	
	            private String x;
	            private String y;
	
	            public String getX() {
	                return x;
	            }
	
	            public void setX(String x) {
	                this.x = x;
	            }
	
	            public String getY() {
	                return y;
	            }
	
	            public void setY(String y) {
	                this.y = y;
	            }
	        }
	    }
#### 5. 天气结果的Bean类
	public class WeatherResult {
	
	    /**
	     * weatherinfo : {"city":"鍖椾含","cityid":"101010100","temp1":"18鈩�","temp2":"31鈩�","weather":"澶氫簯杞槾","img1":"n1.gif","img2":"d2.gif","ptime":"18:00"}
	     */
	
	    private WeatherinfoBean weatherinfo;
	
	    public WeatherinfoBean getWeatherinfo() {
	        return weatherinfo;
	    }
	
	    public void setWeatherinfo(WeatherinfoBean weatherinfo) {
	        this.weatherinfo = weatherinfo;
	    }
	
	    public static class WeatherinfoBean {
	        /**
	         * city : 鍖椾含
	         * cityid : 101010100
	         * temp1 : 18鈩�
	         * temp2 : 31鈩�
	         * weather : 澶氫簯杞槾
	         * img1 : n1.gif
	         * img2 : d2.gif
	         * ptime : 18:00
	         */
	
	        private String city;
	        private String cityid;
	        private String temp1;
	        private String temp2;
	        private String weather;
	        private String img1;
	        private String img2;
	        private String ptime;
	
	        public String getCity() {
	            return city;
	        }
	
	        public void setCity(String city) {
	            this.city = city;
	        }
	
	        public String getCityid() {
	            return cityid;
	        }
	
	        public void setCityid(String cityid) {
	            this.cityid = cityid;
	        }
	
	        public String getTemp1() {
	            return temp1;
	        }
	
	        public void setTemp1(String temp1) {
	            this.temp1 = temp1;
	        }
	
	        public String getTemp2() {
	            return temp2;
	        }
	
	        public void setTemp2(String temp2) {
	            this.temp2 = temp2;
	        }
	
	        public String getWeather() {
	            return weather;
	        }
	
	        public void setWeather(String weather) {
	            this.weather = weather;
	        }
	
	        public String getImg1() {
	            return img1;
	        }
	
	        public void setImg1(String img1) {
	            this.img1 = img1;
	        }
	
	        public String getImg2() {
	            return img2;
	        }
	
	        public void setImg2(String img2) {
	            this.img2 = img2;
	        }
	
	        public String getPtime() {
	            return ptime;
	        }
	
	        public void setPtime(String ptime) {
	            this.ptime = ptime;
	        }
	    }
	}

#### 6. 调用
			URL url=null;
	        try
	       {
	           String clientip ="202.196.96.131";
	           url = new URL("http://api.map.baidu.com/location/ip?ip="+clientip+"&ak=WMSX4qZBGiafOLZ37wqDXCBeMvmElpjG&coor=bd09ll");
	           String responseBaidu =weatherService.getHttpResponseJson(url);
	           if(responseBaidu!=""){
	               BaiduMapAddress baiduAddress = JSON.parseObject(responseBaidu, new TypeReference<BaiduMapAddress>(){});
	               String address=unicodeToString(baiduAddress.getContent().getAddress_detail().getCity());
	               String code="101210101";weatherService.getCityCode(address);
	               // 获取登陆地点的天气
	               //url = new URL("http://www.weather.com.cn/data/cityinfo/"+code+".html");
	               url=new URL("https://api.seniverse.com/v3/weather/now.json?key=mgscxujqhbanf4rb&location="+clientip+"&language=zh-Hans&unit=c");
	               String responseWeather =weatherService.getHttpResponseJson(url);
	               if (responseWeather!=""){
	                   WeatherResult weatherResult = JSON.parseObject(responseWeather, new TypeReference<WeatherResult>(){});
	                
	                   System.out.println(weatherResult.getWeatherinfo().getWeather());
	               }
	           }
	
	           // 获取天气  end
	       }catch (Exception e){
	            System.out.println(e);
	       }