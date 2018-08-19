# 打包
Bindata打包工具，可选(运行可选，打包必选)

> [Bindata安装](https://github.com/jteeuwen/go-bindata#installation)



> 打包静态资源及模板文件须[安装Bindata](https://github.com/jteeuwen/go-bindata#installation)

```shell
# 打包
$ ./build.sh 		    # 默认本机
$ ./build.sh -l		    # 打包Linux平台

# 运行
$ ./echo-web -c conf/conf.toml      # -c指定配置文件，默认conf/conf.toml
```
