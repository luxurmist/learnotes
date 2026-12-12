# Web学习笔记

## 基础

***

### 项目构思
- 我到底想完成什么？
- 网站如何实现我的目标？
- 要做什么，以什么顺序，才能达成我的目标？

### 网络三张表与数据包的四个地址
交换机中有MAC地址表，用于映射MAC地址和它的端口。
路由器中有路由表，用于映射IP地址和它的端口。
主机和路由器中都有ARP缓存表，用于缓存IP和MAC地址的映射关系

数据包包含源IP、目标IP、源MAC、目标MAC

### 一次页面访问的完整链路
> URL解析-DNS-TCP三次握手-TLS-HTTP请求/响应-浏览器解析HTML-DOM/CSSOM-渲染树-布局-绘制-合成。

#### URL
统一资源定位符
```text
http://www.example.com:80/path/to/myfile.html?key1=value1&key2=value2#SomewhereInTheDocument
```
Schem：用于指定访问资源的协议或方法
Authority：包含域名 domain name 和端口 port，由冒号分隔
Path to resource：资源路径
Paramenters：参数，用&符号分隔的键值对列表
Anchor：锚点 #后边的片段标识符不会被发送到服务器

#### DNS
Domain Name System 域名系统，维护域名列表以及与之相关联的资源。

#### TCP
传输控制协议 让两个主机互相连接并传输数据流的重要的网络协议，作用是确保数据包的可靠传输和无误。