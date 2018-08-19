路由设置
===========


# 设置 example2 路由


## 

打开 `router/router.go` 文件
在34行后回车加入
```SHELL
hosts[Conf.Server.DomainExample] = &Host{example2.Routers()}
```
文档会自动引入example2文件(如下内容)，如没有自动引入，请自行添加
```内容是
import "github.com/foxiswho/shop-go/router/example2"
```

并注释
```GO
// hosts[Conf.Server.DomainExample] = &Host{example.Routers()}
```


这里就是配置案例域名及案例2域名路由

最后在项目根目录下执行
```SHELL
run.sh -t -a
```
浏览器查看
```angular2html
http://echo.example.localhost.com/
```