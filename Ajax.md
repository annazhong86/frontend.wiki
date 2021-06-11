# 什么是Ajax
Asynchronous JavaScript And XML
通过在浏览器中向服务器发送异步请求
不是新的编程语言，而是一种将现有的标准组合在一起使用的新方式
## 最大优势
无刷新获取数据
## Ajax优点
* 无需刷新页面而与服务器进行通信
* 允许你根据用户事件来更新部分页面内容
## Ajax缺点
* 没有浏览历史，不能回退
* 存在跨域问题(同源)
* SEO不友好
# XML
* 可扩展标记语言
* 被设计用于传输和存储数据
* HTML中都是预定义标签，而XML中没有预定义标签， 全都是自定义标签， 用来表示一些数据
# HTTP协议
hypertext transport protocol 协议[超文本传输协议]， 协议详细规定了浏览器和万维网服务器之间互相通信的规则
## 请求报文
* 行 POST  /s?ie=utf-8 HTTP/1.1
* 头 Host: domain.com
     Cookie: name=domain
     Content-type: application/x-www-form-urlencoded
     User-Agent: chrome 83
* 空行
* 体 username=admin&password=admin
## 响应报文
* 行 HTTP/1.1 200 ok
* 头 Content-Type: text/html;charset=utf-8
     Content-length: 2048
     Content-encoding: gzip
* 空行
* 体 <html>
     <head></head>
     <body><h1>Hello</h1></body>
     </html>
# Network 

# 原生

# jQuery

# fetch

# axios
# 同源策略
same-origin Policy 最早是由Netscape公司提出， 是浏览器的一种安全策略。
同源： 协议、域名、端口号必须完全相同
违背同源策略就是跨域。

# JSONP
JSON with padding 是一个非官方的跨域解决方案， 纯粹凭借程序员的聪明才智开发出来， 只支持get请求
## JSONP怎么工作的？
    在网页有一些标签天生具有跨域能力， 比如： img link iframe script.
    JSONP就是利用script标签的跨域能力来发送请求的，
## JSONP的使用
* 动态创建一个script标签
``` var script = document.createElement("script"); ```
* 设置script的src， 设置回调函数
``` script.src="http://localhost:3000/testAJAX?callback=abc";```
* 将script插入到文档中
``` document.body.appendChild(script);```

# CORS
## CORS是什么？
Cross-Origin Resource Sharing
官方的跨域解决方案， 特点是不需要在客户端做任何的特殊操作，完全在服务器中进行处理。
跨域资源共享标准新增了一组HTTP首部字段， 允许服务器生命哪些源站通过浏览器有权限访问哪些资源。
## CORS怎么工作



# Reference links
https://www.bilibili.com/video/BV1WC4y1b78y?spm_id_from=pageDriver 