### 正向代理概念
客户端无法直接访问外部的web,需要在客户端所在的网络内架设一台代理服务器,客户端通过代理服务器访问外部的web(需要在客户端的浏览器中设置代理服务器)  
适用于: 
1. 局域网的代理服务器(一般是网关,相当于squid的一般用法)
2. 访问某个受限网络的代理服务器,如教育网访问某些国外网站需要找代理
### 反向代理概念
客户端能访问外部的web,但是不能访问目标web,目标web所在的网络内一台机器充当目标web的代理,客户端直接访问代理就像访问目标web一样(此代理对客户端透明,即客户端不用做如何设置,并不知道实际访问的只是代理而已,以为就是访问的目标)  
适用于:
1. idc的某台目标机器只对内开放web,外部的客户端要访问,就让另一台机器做proxy,外部直接访问proxy即相当于访问目标
2. idc的目标机器的某个特殊的web服务跑在非正常端口如9000,而防火墙上只对外开放了80,此时可在80上做proxy映射到9000,外部访问80即相当于9000

### 用Apache服务器作为Tomcat的代理服务器
1. 在Apache的配置文件（httpd.conf）中打开  
        LoadModule proxy_module modules/mod_proxy.so  
        LoadModule proxy_connect_module modules/mod_proxy_connect.so  
        LoadModule proxy_ftp_module modules/mod_proxy_ftp.so  
        LoadModule proxy_http_module modules/mod_proxy_http.so  
2. 打开`Include conf/extra/httpd-proxy-html.conf` 之后就可以配置虚拟主机了
3. 在conf/extra/httpd-proxy-html.conf配置虚拟主机

       <VirtualHost *:80>
        # 在windows的host文件中配置的域名
        ServerName www.testb.com
        ProxyRequests Off
        <Proxy *>
                Require all granted
        </Proxy>
        // 要访问的服务器和他的端口号
        ProxyPass /hello http://127.0.0.1:8080/hello
        ProxyPassReverse /hello http://127.0.0.1:8080/hello
        </VirtualHost> 

4. 还可以配置虚拟目录

        <VirtualHost *:80>
        ServerName www.testa.com
        # 虚拟目录的位置
        DocumentRoot "E:/web"
        // 虚拟目录的权限
        <Directory "E:/web">
                Require all granted
        </Directory>
        </VirtualHost>