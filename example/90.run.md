# 运行

在启动之前，必须先启动 数据库，redis

首次运行必须带 `-a -t`，更新`assets.go`、`template.go`的资源路径为本地
```shell
./run.sh [-a] [-t]        # -a -t 可选(须安装Bindata)，以debug方式更新assets、template的Bindata资源包
```

#### 浏览器访问

##### 使用代理， 或 使用 docker nginx 访问
```shell
http://echo.example.localhost.com
```
##### 没有使用代理， 或 没有使用 docker nginx 访问
```shell
http://echo.example.localhost.com:8080
```
#### OpenTracing 访问
```shell
http://localhost:8700/traces
```