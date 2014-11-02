## 第1章 Web安全的关键点

* 数据和指令

    在Web的世界中，浏览器为了我们呈现了数据，而这些数据需要通过执行指令在服务器和浏览器之间存储，传输并呈现。在指令这里本章举了两个例子：简单的`SQL`查询语句和`script`标签中的一条Javascript语句，相对于这两个例子，分别会有相应的攻击场景：SQL注入攻击和XSS跨站脚本攻击。

* 浏览器的同源策略

    众多安全策略的一种，规定了不同域的客户端脚本（主要指`Javascript`和`ActionScript`）在没有明确授权（目标站点明确返回HTTP响应头`Access-Control-Allow-Origin: <host>`）的情况下，不能读写对方的资源。

* 信任与信任关系

    * 同一个Web服务器的两个网站A和B，由于B存在漏洞，AB之间没有做好分离，导致A也被入侵。
    * 网站嵌入存在漏洞的第三方内容，而导致被黑

* 社会工程学的作用
* 攻防不单一

    一次完整的渗透会利用到各种攻击手法

* 场景很重要

## 第2章 前端基础

粗略地过了一篇，现在脑子里剩下的几个关键词：HTTP协议相关，如请求头；DOM树，iframe；Javascript对DOM树的操作（创建，删除，修改，读取HTML内容），获取Cookies，获取地址URL中的数据，Ajax（遵循同源策略），Cookie；本地存储（Cookie，UserData，localStorage，local database, Flash Cookie）；CSS；ActionScript（Flash的安全沙箱等）。
