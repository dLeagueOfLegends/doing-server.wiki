#####  
**说明：1和2号接口的整个提交内容用aes加密**  
+ **1.  用户注册接口（用aes加密）：**  
url:/do/gi 
method:POST  
request-data:  
<pre><code>
{  
   nickName : "xxx",   
   sex : 0|1,   //0-女， 1-男  
	age : 21,  
	occupation : "xxx"  
	imei : "xxx"  
	serialCode : "xxx" //运营商相关号  
}
</pre></code>
response-data:  
<pre><code>
    {  
	status : 200,  
	data : {  
			userId : "xxx",  //用户全局唯一ID，可用于环信聊天  
			password : "xxx",  //用户全局唯一ID对应的密码，可用于环信聊天  
			userSerial : "xxx",  //用户imei等设备信息生成的用户标示串  
			token : "xxx"  //以后调用api均要提供该token  
			expire : 7200  //token的过期时间单位s（需要在过期时间前通过/do/ke接口重新获取token）  
		}  
	statusText : "ok"  
    }  
</pre></code>
+ **2.  用户重新获取token（用aes加密）：**  
url:/do/ke  
method:POST  
request-data:  
<pre><code>
{  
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
{  
	userId : "xxx",  //注册接口返回的用户全局唯一ID  
	message : "xxxx",   //状态内容，用aes加密  
	token : "XXXX",  
	img1 : ..  
	img2 : .. //图片内容  
}  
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