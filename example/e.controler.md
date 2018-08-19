创建控制器
==========

# 创建控制器

在`router`目录下创建`example2/index`目录。

在 `example2/index`文件夹内创建 `index.go

内容如下
```GO
package inex

import "github.com/foxiswho/shop-go/module/context"

func IndexHandler(c *context.BaseContext) error {
	c.Set("tmpl", "example2/index/index")
	c.Set("data", map[string]interface{}{
		"title": "Home",
	})

	return nil
}
```

# 创建模板
在`template/pongo2`目录下创建`example2/index`文件夹，并在 `example2/index`文件夹内，创建`index.html`文件
内容如下
```html
你好，这是首页
```
## 使用继承模板
如果要使用继承模板，那么就可以修改 上面的`index.html`文件。内容如下

```html
{% extends "../../base.html" %}

{% block head_title %}
{{title}}
{% endblock %}

{% block head_scripts %}
<script type="text/javascript">
	requirejs(['bootstrap']);
</script>
{% endblock %}

{% block content %}
<div class="container" style="padding:0px 10px; width:900px;">
	<div class="jumbotron">
		<h1>Welcome!</h1>
		<p>吧啦吧啦吧啦！</p>
		{% if _user.Id %}
		<p>Hello {{_user.Username}}!</p>
		{% endif %}
		<p><a class="btn btn-primary btn-lg" href="https://github.com/foxiswho/shop-go" role="button" target="GitHub">GitHub</a></p>
	</div>
</div>
{% endblock %}
```


# 创建路由
在 `router/example2`文件下创建`router.go`文件。

文件内容如下
```go
package example2

import (
	"github.com/labstack/echo"
	mw "github.com/labstack/echo/middleware"

	"github.com/foxiswho/shop-go/middleware/captcha"
	"github.com/foxiswho/shop-go/middleware/staticbin"

	"github.com/foxiswho/shop-go/assets"
	. "github.com/foxiswho/shop-go/module/conf"
	"github.com/foxiswho/shop-go/middleware/opentracing"
	"github.com/foxiswho/shop-go/module/cache"
	"github.com/foxiswho/shop-go/module/render"
	"github.com/foxiswho/shop-go/module/session"
	"github.com/foxiswho/shop-go/module/context"
	"github.com/foxiswho/shop-go/router/example2/index"
)

//---------
// Website Routers
//---------
func Routers() *echo.Echo {
	// Echo instance
	e := echo.New()

	// Context自定义
	e.Use(context.NewBaseContext())
	// Customization
	if Conf.ReleaseMode {
		e.Debug = false
	}
	e.Logger.SetPrefix("example")
	e.Logger.SetLevel(GetLogLvl())

	// Session
	e.Use(session.Session())

	// Middleware
	e.Use(mw.Logger())
	e.Use(mw.Recover())

	// 验证码，优先于静态资源
	e.Use(captcha.Captcha(captcha.Config{
		CaptchaPath: "/captcha/",
		SkipLogging: true,
	}))

	// 静态资源
	switch Conf.Static.Type {
	case BINDATA:
		e.Use(staticbin.Static(assets.Asset, staticbin.Options{
			Dir:         "/",
			SkipLogging: true,
		}))
	default:
		e.Static("/assets", "./assets")
	}

	// Gzip，在验证码、静态资源之后
	// 验证码、静态资源使用http.ServeContent()，与Gzip有冲突，Nginx报错，验证码无法访问
	e.Use(mw.GzipWithConfig(mw.GzipConfig{
		Level: 5,
	}))

	// OpenTracing
	if !Conf.Opentracing.Disable {
		e.Use(opentracing.OpenTracing("example"))
	}
	////////////////////////////
	////////////////////////////
	// CSRF
	e.Use(mw.CSRFWithConfig(mw.CSRFConfig{
		ContextKey:  "_csrf",
		TokenLookup: "form:_csrf",
	}))

	// 模板
	e.Renderer = render.LoadTemplates()
	e.Use(render.Render())

	// Cache
	e.Use(cache.Cache())
	// AuthUser
	//e.Use(auth.New(model.GenerateAnonymousUser))
	//e.Use(auth.New(serviceAuth.GenerateAnonymousUser))
	// Routers
	index_group := e.Group("")
	{
		index_group.GET("/", context.Handler(index.IndexHandler))
	}
	return e
}

```



