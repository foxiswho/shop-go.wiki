# 框架安装

这里只针对 SHOP-GO 


# 源码下载
```shell
go get github.com:foxiswho/shop-go
```
下载完成后，默认目录是`$GOPATH`中的第一个目录.

例如:
```SHELL
echo $GOPATH
//返回
/Users/fox/go/gopath:/Users/fox/go/mypath
```
那么默认的目录是`/Users/fox/go/gopath`

打开项目目录：
```SHELL
cd /Users/fox/go/gopath/src/github.com/foxiswho/shop-go
```
此目录就是 源码下载的目录

# 依赖安装
源码下载或拉取成功后，并不能立即 执行，因为相关依赖的库还没下载好

这里提供三种方式依赖安装

## gopkg


## glide

> [glide工具安装](https://github.com/Masterminds/glide#install)

> .glide/mirrors.yaml[设置参考](glide.mirrors.yaml)
```shell
# 编辑mirrors.yaml，或命令行glide mirror set [original] [replacement] --vcs [type]
$ vi ~/.glide/mirrors.yaml

# 查看glide mirror
$ glide mirror list

$ cd $GOPATH/src/github.com/hb-go
$ glide install
```

## 手动安装依赖
```SHELL
#bindata 安装 https://github.com/jteeuwen/go-bindata#installation
go get -u github.com/jteeuwen/go-bindata/...

# casbin
go get github.com/casbin/casbin
go get github.com/casbin/xorm-adapter



```