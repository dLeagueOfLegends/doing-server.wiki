#####  
**说明：1和2号接口的整个提交内容用aes加密**  
**服务器ip：121.42.33.1**  
+ **1.  用户注册接口（用aes加密）：**  
url:/do/gi 
method:POST  
request-data:  
<pre><code>
imgFile :   // 用户上传头像文件的流
imgSelect :  int //用户选择预设的头像，用数字做头像的标号
data : {    // 整个data的json进行aes加密对加密的byte生成base64
    nickName : "xxx",   
    sex : 0|1,   //0-女， 1-男  
    age : 21,  
    occupation : "xxx"  
    deviceCode : "xxx" //设备相关信息算出的md5  
}
</pre></code>
response-data:  
<pre><code>
    {  
	status : 200,  
	data : {  
			userId : "xxx",  //用户全局唯一ID，可用于环信聊天  
			password : "xxx",  //用户全局唯一ID对应的密码，可用于环信聊天   
			token : "xxx"  //以后调用api均要提供该token  
			expire : 7200  //token的过期时间单位s（需要在过期时间前通过/do/ke接口重新获取token）  
		}  
	statusText : "ok"  
    }  
</pre></code>
+ **2.  用户重新获取token（用aes加密）：**  
url:/do/ke  
method:GET  
request-data:  
<pre><code>
data: {  
    userId : "xxx",  //注册接口返回的用户全局唯一ID  
    password : "xxx",  //注册接口返回的用户全局唯一ID对应的密码  
}  
</pre></code>
response-data:  
<pre><code>
{  
	status : 200,  
	data : {  
			token : "xxx"  //以后调用api均要提供该token  
			expire : 7200  //token的过期时间单位s（需要在过期时间前重新获取token）  
		}  
	statusText : "ok"  
}  
</pre></code>
+ **3. 发布状态接口：**  
url:/doing/pub  
method:POST  
request-data:  
<pre><code>
userId : "xxx",  //注册接口返回的用户全局唯一ID  
message : "xxxx",   //状态内容，用aes加密  
device : "iphone5s",
position : "北京市",
token : "XXXX",  
imgCount : 2, //状态的图片数量  
img1 : ..  
img2 : .. //图片内容  
</pre></code>
response-data:  
<pre><code>
{  
	status : 200    
	data : {  
		doingId : 123 //状态的id  
	}  
	statusText : "ok"  
}  
</pre></code>
+ **4. 用户信息获取接口：**  
url: /userinfo/get  
method: GET  
request-param:  
<pre><code>
userId : "xxx",  //注册接口返回的用户全局唯一ID  
token : "XXXX"  
</pre></code>
response-data:  
<pre><code>
{  
	status : 200    
	data : {  
		nickName : "xxx",  
                icon : "http://xxx", //用户头像的url  
		sex : 0|1,   //0-女， 1-男  
		age : 21,  
		occupation : "xxx"  
	}  
	statusText : "ok"  
}
</pre></code>
+ **5. 用户信息保存接口：**   
url: /userinfo/save  
method: POST  
request-data:  
<pre><code>
user: {  
    userId : "xxx",  
    nickName : "xxx",  
    sex : 0|1,   //0-女， 1-男  
    age : 21,  
    occupation : "xxx"  
}  
</pre></code>
response-data:  
<pre><code>
{  
	status : 200    
	data : {}  
	statusText : "ok"  
}
</pre></code>
+ **6. 获取全网在干嘛列表：**  
url: /doing/global/list  
method: GET  
request-param:  
<pre><code>
userId : "xxx",  //注册接口返回的用户全局唯一ID  
token : "XXXX"  
page: 1 //当前页
pageSize: 10 
</pre></code>
response-data:  
<pre><code>
{  
	status : 200    
	data : {  
		allCount: '' //所有状态的总数  
		list: [  
			{  
				user: {  //该状态所属的用户的用户信息  
					userId: 'xxx', //该状态所属的用户id  
					nickName: 'xxx', //该状态所属的用户名  
                                        icon : "http://xxx", //用户头像的url  
					sex : 0|1,   //0-女， 1-男  
					age : 21,  
					occupation : "xxx"  
				},  
                                doingId : 123, //状态的id  
				message : "xxxx",   //状态内容，用aes加密  
				device : "iphone", //用户发布消息的手机设备  
				position : "xxx", //用户位置  
                                publicTime : 123453556, //状态发布的时间戳  
                                commentCount : 1, //该状态的评论数  
				imgCount : 2 , //上传的图片数量  
				imgList: [  
					url1, url2 ... //图片的地址列表  
				]  
			},  
			.....  
		]  
	}  
	statusText : "ok"  
}
</pre></code>
+ **7. 获取切词匹配后的在干嘛列表（点击右上角的提示数字进入）：**  
url: /doing/fit/list  
method: GET  
request-param:  
<pre><code>
doingId: "xx"  
token : "XXXX"  
page: 1 //当前页
pageSize: 10 
</pre></code>
response-data:  
<pre><code>
{  
	status : 200    
	data : {  
		allCount: '' //所有状态的总数,主要考虑到做成翻页  
		list: [  
			{  
				user: {  //该状态所属的用户的用户信息  
					userId: 'xxx', //该状态所属的用户id  
					nickName: 'xxx', //该状态所属的用户名  
                                        icon : "http://xxx", //用户头像的url  
					sex : 0|1,   //0-女， 1-男  
					age : 21,  
					occupation : "xxx"  
				},  
                                doingId : 123, //状态的id  
				message : "xxxx",   //状态内容，用aes加密  
				doingId: "xx" //该状态的id  
			},  
			.....  
		]  
	}  
	statusText : "ok"  
}
</pre></code>
+ **8. 发表评论：**  
url: /comment/pub  
method: POST
request-param:  
<pre><code>
doingId: "xx"  
token : "XXXX"  
userId: userId  
message: "" //评论的内容  
</pre></code>
response-data:  
<pre><code>
{  
	status : 200    
	data : {  	
	}  
	statusText : "ok"  
}
</pre></code>
+ **9. 获取评论列表：**  
url: /comment/list 
method: GET
request-param:  
<pre><code>
doingId: "xx"  
token: "XXXX"  
page: 1  
pageSize: 10  
</pre></code>
response-data:  
<pre><code>
{  
	status : 200    
	data : {  
		allCount: '' //所有状态的总数,主要考虑到做成翻页  
		list: [  
			{  
				user: {  //该状态所属的用户的用户信息  
					userId: 'xxx', //该状态所属的用户id  
					nickName: 'xxx', //该状态所属的用户名  
					sex : 0|1,   //0-女， 1-男  
					age : 21,  
					occupation : "xxx"  
				},  
				message : "xxxx",   //评论内容  
				publishTime: "xx" //发布时间 
			},  
			.....  
		]  
	}  
	statusText : "ok"  
}
</pre></code>