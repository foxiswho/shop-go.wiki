# 配置

# 导入数据库
新建mysql数据库名`shop_go`,导入数据库文件`./res/shop_go.sql`

# 数据库配置 mysql
编辑配置文件
`./conf/conf.toml`，修改如下信息
```shell
[database]
name = "shop_go"            #数据库名称
user_name = "root"          #用户名
pwd  = "root"               #密码
host = "127.0.0.1"          #服务器IPE
port = "3306"               #端口
```

# 缓存配置

## redis
因为`shop-go`使用的是redis,这里只配置 `redis` 即可。
```shell
# ./conf/conf.toml
[redis]
server = "127.0.0.1:6379"       #IP和端口
pwd = ""                        #密码，如没有密码，默认空字符串

[memcached]
server = "localhost:11211"
```


## 其他配置

> 可选需修改session、cache的store配置
- session_store = "REDIS"
- cache_store = "REDIS"

```SHELL
# REDIS,FILE,COOKIE(COOKIE Default)
session_store = "REDIS"

# REDIS,MEMCACHED,IN_MEMORY(IN_MEMORY Default)
cache_store = "REDIS"
```

#



