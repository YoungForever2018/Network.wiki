## Proxy
系统可以通过代理服务器访问web, 出于安全原因、过滤出站请求、性能。基于URL类的Java程序可以使用大多数常见的代理服务器和协议。选择使用URL类优于在原始socket上处理HTTP或其他客户端。

Proxy类可以为不同的远程主机选择不同的代理服务器。

> 三种代理模式
``` Java
Proxy.Type.HTTP
Proxy.Type.SOCKS
Proxy.Type.DIRECT
```

代理的其他重要信息包括地址和端口，用SocketAddress对象表示。
``` Java
SocketAddress address = new InetSocketAddress("proxy.example.com",80);
Proxy proxy = new Proxy(Proxy.Type.HTTP, address);
```

## ProxySelector
每个运行中的虚拟机都有一个ProxySelector对象，用来确定不同连接的代理服务器。默认的ProxySelector只检查系统熟属性和URL协议，来决定如何连接到不同的主机。也可以安装自己的ProxySelector子类代替默认的选择器，根据协议、主机、路径、日期时间和其他标准来选择不同的代理。

> select()抽象方法
```Java
/**
  * The format of the URI is defined as follow:
  * <UL>
  * <LI>http URI for http connections: http://www.example.com/  or  ftp://ftp.example.com/pub/files</LI>
  * <LI>https URI for https connections
  * <LI>{@code socket://host:port}<br>
  *     for tcp client sockets connections ： soceket://www.example.com:80 </LI>
  * </UL>
 */
public abstract List<Proxy> select(URI uri){}; 

//回调方法，表明连接不能建立
public abstract void connectFailed(URI uri, SocketAddress sa, IOException ioe){}
```

## Authenticator 
为使用HTTP认证自我保护的网站提供用户名和口令


